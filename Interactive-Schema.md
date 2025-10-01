# 10.1. System Context (C4-Level 1)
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
# 10.2. Deployment View (Self-Hosted, Single Node + External Services)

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
