# 1. System Context (C4-Level 1)
```mermaid
graph TB
  %% Entities
  user["Senior Learner<br/>(Web/Mobile Browser)"]
  trainer[Trainer / Admin]
  moodle[(Moodle LMS)]
  bbb[BigBlueButton Server]
  zoom[Zoom Cloud]
  vimeo[Vimeo/YouTube]
  mail[SMTP / Transactional Email]
  ga["Analytics (Matomo/GA)"]
  sso["SSO (Google/Microsoft)<br/>(Optional)"]
  erasmus["Erasmus+ Reporting<br/>(Exports/CSV/API)"]
  cdn["CDN (Optional)"]
  
  %% Grouping
  subgraph DC[Hosting Environment]
    moodle
    cdn
  end

  %% Edges
  user -- HTTPS --> cdn
  cdn -- origin --> moodle
  user -- HTTPS --> moodle
  trainer -- HTTPS (Admin UI) --> moodle
  moodle -- LTI/Plugin/Webhooks --> bbb
  moodle -- LTI/Plugin --> zoom
  moodle -- Embed/API --> vimeo
  moodle -- SMTP --> mail
  moodle -- JS/SDK --> ga
  moodle -- OAuth2/SAML --> sso
  moodle -- Exports/API --> erasmus

```
# 2. Deployment View (Self-Hosted, Single Node + External Services)

```mermaid
flowchart TB
  subgraph OnPrem[On-Premises / VPS Host]
    subgraph srv[Ubuntu Server LTS]
      nginx["Nginx/Apache<br/>TLS (Let's Encrypt)"]
      php[PHP-FPM 8.x]
      moodle["Moodle App Code<br/>plugins, themes"]
      datadir["File Storage (/moodledata)"]
      cron["System Cron / Moodle Cron"]
      fail2ban["Fail2Ban / UFW"]
    end
    db[(MariaDB/MySQL)]
    backup[Backup Agent<br/>rsync/rclone to Offsite]
    prom[Monitoring Agent<br/>node_exporter]
  end

  subgraph Net[Internet]
    cdn["CDN (Optional)"]
    dns[DNS]
  end

  subgraph Ext[External Services]
    bbb[BigBlueButton Server]
    zoom[Zoom Cloud]
    vimeo[Vimeo/YouTube]
    smtp[SMTP Provider]
    analytics[Matomo/Google Analytics]
  end

  dns --> cdn
  cdn --> nginx
  nginx --> php --> moodle
  moodle --> db
  moodle --> datadir
  cron --> moodle
  moodle --> smtp
  moodle --> analytics
  moodle --> bbb
  moodle --> zoom
  moodle --> vimeo
  backup --> datadir
  backup --> db
  prom --> srv

```
# 3. Deployment View (Cloud, Scalable)
```mermaid
flowchart LR
  subgraph Cloud[VPC / Cloud Provider]
    alb["Managed Load Balancer (HTTPS)"]
    autoscale["App Instances (Moodle PHP)"]
    fs["(Shared Filesystem: NFS/S3+FS gateway)"]
    rds["(Managed DB: MySQL/MariaDB)"]
    redis["(Redis Cache: Sessions/MUC)"]
    cron["Scheduled Cron Job"]
    waf["WAF / Rate Limits"]
    mon["Monitoring & Logs"]
  end

  cdn[CDN] --> alb
  waf --> alb
  alb --> autoscale
  autoscale --> fs
  autoscale --> redis
  autoscale --> rds
  cron --> autoscale
  autoscale --> mon

  zoom[Zoom]
  bbb[BigBlueButton]
  vimeo[Vimeo/YouTube]
  smtp[SMTP]

  autoscale --> zoom
  autoscale --> bbb
  autoscale --> vimeo
  autoscale --> smtp
```

# 4. Logical Containers (C4-Level 2)
```mermaid
graph TB
  browser["Web/Mobile Browser"]
  subgraph LMS[Moodle LMS]
    ui["Theme/UI Layer<br/>(Boost child theme, accessibility)"]
    mod["Course Modules<br/>(Quiz, Assign, Forum, H5P, SCORM)"]
    integ["Integrations<br/>(Zoom/BBB, Vimeo, SSO)"]
    repo["Repositories & File API"]
    cache["Cache Layer (Redis/MUC)"]
    cron["Cron Tasks (Analytics, Backups, Cleanup)"]
  end
  db[(Relational DB)]
  fs["(File Store /moodledata or S3)"]
  analytics[Analytics]
  smtp[SMTP]

  browser --> ui
  ui --> mod
  mod --> repo
  ui --> integ
  ui --> cache
  mod --> cache
  ui --> db
  mod --> db
  repo --> fs
  ui --> analytics
  ui --> smtp

```

# 5. Data Flow: “Watch Video & Complete Quiz”
```mermaid
sequenceDiagram
  participant U as User (Senior)
  participant W as Web Browser
  participant M as Moodle
  participant V as Video Host (Vimeo/YouTube)
  participant DB as DB
  participant FS as File Store
  participant C as Cache (Redis)

  U->>W: Open course page
  W->>M: GET course page (HTTPS)
  M->>C: Fetch cached course sections
  alt cache miss
    M->>DB: Query course, modules, availability
    DB-->>M: Rows
    M->>C: Set cache
  end
  M-->>W: HTML w/ embedded video + quiz links

  U->>W: Click play video
  W->>V: Request video stream
  V-->>W: HLS/DASH segments

  U->>W: Open quiz
  W->>M: Start attempt
  M->>DB: Create attempt, load questions
  DB-->>M: Attempt ID, question data
  M-->>W: Render quiz page

  U->>W: Submit answers
  W->>M: POST responses
  M->>DB: Grade, store results
  M-->>W: Display score & completion

```
# 6. BigBlueButton/Zoom/GMeet Live Session Integration
```mermaid
sequenceDiagram
  participant T as Trainer
  participant M as Moodle
  participant L as Learners
  participant Z as Zoom/BBB

  T->>M: Create "Live Session" activity
  M->>Z: API call to schedule meeting/room
  Z-->>M: Meeting ID/Join URLs
  M-->>L: Activity visible w/ Join button
  L->>M: Click Join
  M-->>L: Redirect w/ auth token/URL
  L->>Z: Join meeting
  Z-->>M: Webhook (attendance/recording)
  M-->>T: Logs & grades updated

```
# 7. Backup & Disaster Recovery
```mermaid
flowchart TB
  subgraph Primary[Primary Environment]
    db[(DB)]
    fs["(File Store /moodledata)"]
    app[Moodle App]
    cron[Cron Backup Tasks]
  end

  subgraph Backup[Offsite/Cold Storage]
    enc[Encrypted Backups]
    rpo[RPO Target: 24h]
    rto[RTO Target: 8h]
  end

  cron --> db
  cron --> fs
  db -- mysqldump/Percona --> enc
  fs -- rsync/rclone --> enc
  enc -->|"Verified restores (monthly)"| app

```
# 8. Security Controls & Network Zones\
```mermaid
flowchart LR
  user[Users] --> wan[Internet]

  subgraph DMZ[DMZ]
    lb[Load Balancer / Reverse Proxy]
    waf[WAF / Bot Protection]
  end

  subgraph APP[Application Network]
    app1[Moodle App Nodes]
    cache[(Redis)]
  end

  subgraph DATA[Data Network]
    db[(DB)]
    store["(Object Storage/NFS)"]
  end

  wan --> waf --> lb --> app1
  app1 --> cache
  app1 --> db
  app1 --> store

  classDef locked fill:#221f22,stroke:#333,stroke-width:2px
  db:::locked
  store:::locked

```
# 9. Content Delivery (with optional CDN)
```mermaid
sequenceDiagram
  participant U as User
  participant DNS as DNS
  participant CDN as CDN
  participant LB as Load Balancer/Proxy
  participant APP as Moodle App
  participant FS as File Store

  U->>DNS: Resolve moodle.example.org
  DNS-->>U: CDN edge IP
  U->>CDN: GET /theme/assets.css
  alt Cache hit
    CDN-->>U: Edge cache response
  else Cache miss
    CDN->>LB: Fetch origin
    LB->>APP: Request asset
    APP->>FS: Get file
    FS-->>APP: File bytes
    APP-->>CDN: Response
    CDN-->>U: Cached asset
  end

```