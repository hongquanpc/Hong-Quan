# 03. Database

PostgreSQL 15 trở lên. Khóa chính là UUID do ứng dụng tạo (nên dùng UUIDv7 để chỉ mục gọn). Đoạn SQL dưới là điểm khởi đầu cho migration.

```sql
CREATE EXTENSION IF NOT EXISTS citext;

-- ===== Tài khoản =====
CREATE TABLE users (
  id uuid PRIMARY KEY,
  email citext NOT NULL UNIQUE,
  name text,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE teams (
  id uuid PRIMARY KEY,
  name text NOT NULL,
  plan text NOT NULL DEFAULT 'free',
  status text NOT NULL DEFAULT 'active' CHECK (status IN ('active','under_review','suspended')),
  suspended_reason text,
  rate_limit_per_second int NOT NULL DEFAULT 10,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE team_members (
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  user_id uuid NOT NULL REFERENCES users ON DELETE CASCADE,
  role text NOT NULL CHECK (role IN ('owner','admin','member')),
  PRIMARY KEY (team_id, user_id)
);

-- ===== Tên miền và API key =====
CREATE TABLE domains (
  id uuid PRIMARY KEY,
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  name citext NOT NULL,
  region text NOT NULL,
  status text NOT NULL DEFAULT 'not_started'
    CHECK (status IN ('not_started','pending','verified','failed','partially_verified','partially_failed')),
  return_path_label text NOT NULL DEFAULT 'send',
  dkim_selector text NOT NULL,
  dkim_public_key text NOT NULL,
  tracking_subdomain text,
  open_tracking boolean NOT NULL DEFAULT false,
  click_tracking boolean NOT NULL DEFAULT false,
  tls text NOT NULL DEFAULT 'opportunistic' CHECK (tls IN ('opportunistic','enforced')),
  verified_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (team_id, name)
);
-- Một tên miền chỉ được một team xác minh tại một thời điểm.
CREATE UNIQUE INDEX domains_one_verified_owner ON domains (name) WHERE status = 'verified';

CREATE TABLE domain_records (
  id uuid PRIMARY KEY,
  domain_id uuid NOT NULL REFERENCES domains ON DELETE CASCADE,
  record text NOT NULL CHECK (record IN ('SPF','DKIM','Receiving','Tracking','TrackingCAA')),
  type text NOT NULL CHECK (type IN ('MX','TXT','CNAME','CAA')),
  name text NOT NULL,
  value text NOT NULL,
  priority int,
  ttl text NOT NULL DEFAULT 'Auto',
  status text NOT NULL DEFAULT 'not_started',
  last_checked_at timestamptz
);
CREATE INDEX ON domain_records (domain_id);

CREATE TABLE api_keys (
  id uuid PRIMARY KEY,
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  name text NOT NULL,
  key_prefix text NOT NULL,             -- vài ký tự đầu, để hiển thị
  key_hash bytea NOT NULL UNIQUE,       -- SHA-256 của toàn bộ key
  permission text NOT NULL CHECK (permission IN ('full_access','sending_access')),
  domain_id uuid REFERENCES domains ON DELETE CASCADE,
  last_used_at timestamptz,
  revoked_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  CHECK (domain_id IS NULL OR permission = 'sending_access')
);
CREATE INDEX ON api_keys (team_id);

-- ===== Danh bạ =====
CREATE TABLE contacts (
  id uuid PRIMARY KEY,
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  email citext NOT NULL,
  first_name text,
  last_name text,
  unsubscribed boolean NOT NULL DEFAULT false,
  properties jsonb NOT NULL DEFAULT '{}',
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (team_id, email)
);

CREATE TABLE contact_properties (
  id uuid PRIMARY KEY,
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  key text NOT NULL CHECK (key ~ '^[A-Za-z0-9_]{1,50}$'),
  type text NOT NULL CHECK (type IN ('string','number','boolean')),
  fallback_value jsonb,
  UNIQUE (team_id, key)
);

CREATE TABLE segments (
  id uuid PRIMARY KEY,
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  name text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE segment_contacts (
  segment_id uuid NOT NULL REFERENCES segments ON DELETE CASCADE,
  contact_id uuid NOT NULL REFERENCES contacts ON DELETE CASCADE,
  PRIMARY KEY (segment_id, contact_id)
);
CREATE INDEX ON segment_contacts (contact_id);

CREATE TABLE topics (
  id uuid PRIMARY KEY,
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  name varchar(50) NOT NULL,
  description varchar(200),
  default_subscription text NOT NULL CHECK (default_subscription IN ('opt_in','opt_out')),
  visibility text NOT NULL DEFAULT 'private' CHECK (visibility IN ('public','private')),
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE contact_topics (
  contact_id uuid NOT NULL REFERENCES contacts ON DELETE CASCADE,
  topic_id uuid NOT NULL REFERENCES topics ON DELETE CASCADE,
  subscription text NOT NULL CHECK (subscription IN ('opt_in','opt_out')),
  updated_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (contact_id, topic_id)
);

-- ===== Template và broadcast =====
CREATE TABLE templates (
  id uuid PRIMARY KEY,
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  name text NOT NULL,
  alias text,
  draft jsonb NOT NULL,                 -- from, subject, reply_to, html, text, variables
  published jsonb,                      -- bản đang dùng để gửi; NULL = chưa xuất bản
  published_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (team_id, alias)
);

CREATE TABLE broadcasts (
  id uuid PRIMARY KEY,
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  segment_id uuid REFERENCES segments ON DELETE SET NULL,
  topic_id uuid REFERENCES topics ON DELETE SET NULL,
  name text,
  from_address text NOT NULL,
  reply_to text[] NOT NULL DEFAULT '{}',
  subject text NOT NULL,
  preview_text text,
  html text,
  text_body text,
  status text NOT NULL DEFAULT 'draft'
    CHECK (status IN ('draft','scheduled','sending','sent','canceled','paused')),
  scheduled_at timestamptz,
  sent_at timestamptz,
  expand_cursor uuid,                   -- contact_id cuối cùng đã xử lý
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON broadcasts (team_id, created_at DESC);

-- ===== Email =====
CREATE TABLE emails (
  id uuid PRIMARY KEY,
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  domain_id uuid REFERENCES domains ON DELETE SET NULL,
  api_key_id uuid REFERENCES api_keys ON DELETE SET NULL,
  broadcast_id uuid REFERENCES broadcasts ON DELETE SET NULL,
  contact_id uuid REFERENCES contacts ON DELETE SET NULL,
  topic_id uuid REFERENCES topics ON DELETE SET NULL,
  from_address text NOT NULL,
  reply_to text[] NOT NULL DEFAULT '{}',
  subject text NOT NULL,
  headers jsonb NOT NULL DEFAULT '{}',
  tags jsonb NOT NULL DEFAULT '[]',
  body_s3_key text,                     -- html/text nằm ở S3, bị xóa khi hết hạn lưu
  provider_message_id text UNIQUE,
  last_event text NOT NULL,
  failure_reason text,
  scheduled_at timestamptz,
  sending_started_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (broadcast_id, contact_id)     -- chạy lại broadcast không tạo email trùng
);
CREATE INDEX ON emails (team_id, created_at DESC, id DESC);
CREATE INDEX emails_due ON emails (scheduled_at) WHERE last_event = 'scheduled';
CREATE INDEX emails_stuck ON emails (sending_started_at) WHERE last_event = 'sending';

CREATE TABLE email_recipients (
  id uuid PRIMARY KEY,
  email_id uuid NOT NULL REFERENCES emails ON DELETE CASCADE,
  kind text NOT NULL CHECK (kind IN ('to','cc','bcc')),
  address citext NOT NULL,
  status text NOT NULL DEFAULT 'queued',
  UNIQUE (email_id, kind, address)
);
CREATE INDEX ON email_recipients (address);

CREATE TABLE email_attachments (
  id uuid PRIMARY KEY,
  email_id uuid NOT NULL REFERENCES emails ON DELETE CASCADE,
  filename text NOT NULL,
  content_type text NOT NULL,
  content_id text,
  size_bytes bigint NOT NULL,
  s3_key text NOT NULL
);
CREATE INDEX ON email_attachments (email_id);

CREATE TABLE email_events (
  id uuid PRIMARY KEY,
  email_id uuid NOT NULL REFERENCES emails ON DELETE CASCADE,
  team_id uuid NOT NULL,
  type text NOT NULL,                   -- email.delivered, email.bounced...
  recipient citext,
  data jsonb NOT NULL DEFAULT '{}',
  dedupe_key text NOT NULL UNIQUE,      -- chặn xử lý lặp
  occurred_at timestamptz NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON email_events (email_id, occurred_at);
CREATE INDEX ON email_events (team_id, type, occurred_at);

CREATE TABLE suppressions (
  id uuid PRIMARY KEY,
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  email citext NOT NULL,
  origin text NOT NULL CHECK (origin IN ('bounce','complaint','manual')),
  source_id uuid,                       -- email gây ra việc chặn
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (team_id, email)
);

-- ===== Webhook =====
CREATE TABLE webhooks (
  id uuid PRIMARY KEY,
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  endpoint text NOT NULL,
  events text[] NOT NULL,
  status text NOT NULL DEFAULT 'enabled' CHECK (status IN ('enabled','disabled')),
  secret_encrypted bytea NOT NULL,      -- phải giải mã được để ký
  previous_secret_encrypted bytea,
  previous_secret_expires_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON webhooks (team_id);

CREATE TABLE webhook_deliveries (
  id uuid PRIMARY KEY,                  -- cũng là header webhook-id
  webhook_id uuid NOT NULL REFERENCES webhooks ON DELETE CASCADE,
  event_type text NOT NULL,
  source_event_id uuid NOT NULL,
  payload jsonb NOT NULL,
  status text NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','success','failed')),
  attempt_count int NOT NULL DEFAULT 0,
  next_attempt_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (webhook_id, source_event_id)
);
CREATE INDEX ON webhook_deliveries (next_attempt_at) WHERE status = 'pending';

CREATE TABLE webhook_attempts (
  id uuid PRIMARY KEY,
  delivery_id uuid NOT NULL REFERENCES webhook_deliveries ON DELETE CASCADE,
  response_status int,
  response_body text,                   -- cắt còn 1 KB
  error text,
  duration_ms int NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON webhook_attempts (delivery_id);

-- ===== Hạ tầng =====
CREATE TABLE idempotency_keys (
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  endpoint text NOT NULL,
  key varchar(256) NOT NULL,
  request_hash bytea NOT NULL,
  response jsonb,                       -- NULL = request đầu đang chạy
  expires_at timestamptz NOT NULL,
  PRIMARY KEY (team_id, endpoint, key)
);
CREATE INDEX ON idempotency_keys (expires_at);

CREATE TABLE outbox (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  queue text NOT NULL,
  payload jsonb NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  dispatched_at timestamptz
);
CREATE INDEX outbox_pending ON outbox (id) WHERE dispatched_at IS NULL;

CREATE TABLE usage_counters (
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  period text NOT NULL CHECK (period IN ('day','month')),
  period_start date NOT NULL,           -- theo UTC
  emails int NOT NULL DEFAULT 0,
  PRIMARY KEY (team_id, period, period_start)
);

CREATE TABLE api_logs (
  id uuid PRIMARY KEY,
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  api_key_id uuid,
  method text NOT NULL,
  endpoint text NOT NULL,
  response_status int NOT NULL,
  user_agent text,
  request_body jsonb,                   -- đã bỏ html, text, attachments
  response_body jsonb,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON api_logs (team_id, created_at DESC);

CREATE TABLE audit_logs (
  id uuid PRIMARY KEY,
  team_id uuid NOT NULL REFERENCES teams ON DELETE CASCADE,
  actor_user_id uuid,
  action text NOT NULL,
  target text,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON audit_logs (team_id, created_at DESC);
```

## Ghi chú

- **Khóa ngoại không kiểm tra cùng team.** Khi nhận `segment_id`, `topic_id`, `domain_id` từ khách, code phải kiểm tra chúng thuộc team đó.
- **Hạn mức:** tăng bộ đếm bằng một câu `INSERT ... ON CONFLICT DO UPDATE ... WHERE emails + n <= giới_hạn RETURNING`. Không có dòng trả về nghĩa là vượt mức. Cách này không bị sai khi nhiều request chạy cùng lúc. Lần chèn đầu không qua điều kiện `WHERE`, nên phải tạo dòng 0 trước.
- **Lưu trữ:** job hằng ngày xóa email, sự kiện và log quá hạn theo gói. S3 dùng cùng thời hạn. `suppressions` không bao giờ tự xóa.
- **Khi `emails` vượt khoảng 100 triệu dòng**, phân mảnh theo tháng. Làm sớm chỉ thêm phức tạp.
