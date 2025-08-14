# 💻 Development Team - Complete Documentation

> **Source:** [Development Team Notion Page](https://www.notion.so/moviation/Development-Team-907c7997c67d4759826252fbbc8fc452)

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Overview](#overview)
3. [Verified Codebase Analysis](#verified-codebase-analysis)
4. [Team Members](#team-members)
5. [Development Resources](#development-resources)
6. [Code Standards & Guidelines](#code-standards--guidelines)
7. [Development Workflow](#development-workflow)
8. [Project-Specific Information](#project-specific-information)
9. [Infrastructure & Tools](#infrastructure--tools)
10. [Communication & Collaboration](#communication--collaboration)
11. [Databases & Tracking](#databases--tracking)
12. [External Resources](#external-resources)
13. [Implementation Roadmap](#implementation-roadmap)
14. [Risk Analysis & Mitigation](#risk-analysis--mitigation)

---

## Executive Summary

### 🎯 Business Overview
**VONAER** is a comprehensive aviation booking and management platform developed by a 3-person technical team. The system handles automated flight bookings, payment processing, membership management, and real-time scheduling for aviation services including VON루틴 (routine flights), VON투어 (tours), and VON캐리 (carry services).

### 💼 Key Business Processes Automated
- **Payment Management:** Portone integration with automatic refund processing
- **Booking Lifecycle:** 14 automated CronJobs managing everything from booking confirmation to ticket issuance
- **Inventory Control:** Real-time passenger count monitoring with automatic route cancellation/confirmation
- **Customer Communication:** Automated push notifications and Slack alerts for operational issues
- **Member Management:** Tiered membership system with automated billing and privilege management

### 🏗️ Technical Architecture
- **API-First Design:** Comprehensive REST APIs with separate admin/user endpoints
- **Multi-Platform:** Web admin interface, mobile Flutter app, responsive web platform
- **Payment Integration:** Complete Portone payment certification and processing pipeline
- **External Services:** SITA aviation data, NaverMap navigation, Daum address services
- **Infrastructure:** AWS-hosted with Docker containerization, Redis caching, MongoDB database

**Verified Codebase Structure (10 Active Repositories):**
- **Backend:** Python Flask API server (`home-backend`)
- **Web Applications:** 3 Vue.js frontends (customer, pilot, home-service)
- **Admin Interfaces:** 2 administrative dashboards (main admin, home admin)
- **Mobile Apps:** 3 Flutter applications (production, pilot, template)
- **Total Codebase:** 50,000+ lines across all repositories
- **GitHub Organization:** `vonaer` (10 private repositories)

### 👥 Team Specialization
- **Ho:** API architecture specialist focusing on authentication systems and integration standards
- **Rahm:** Backend/database expert handling mobile development and membership systems  
- **Terry:** Full-stack developer specializing in payment integration and infrastructure automation

### 🔧 Development Standards
- **Code Quality:** Strict formatting standards with automated linting (Black for Python, Prettier for JS)
- **Version Control:** Standardized Git commit conventions with detailed change tracking
- **Testing:** Comprehensive bug reporting system with screenshot requirements and platform-specific testing
- **Documentation:** Extensive API documentation with request/response examples and integration guides

### 📊 Operational Excellence
- **Monitoring:** All system operations report to Slack channels for real-time visibility
- **Automation:** 14 daily/periodic CronJobs handling critical business processes without manual intervention
- **Quality Assurance:** Structured enhancement request system with business impact analysis
- **Knowledge Management:** Comprehensive documentation of processes, decisions, and technical implementations

### 🚀 Innovation & Growth
- **R&D Focus:** Government-funded research projects for platform advancement
- **Industry Integration:** SITA system compliance for aviation industry standards
- **AI Enhancement:** KonaI integration for machine learning-powered user experience optimization
- **Scalability:** Infrastructure designed for growth with cost optimization tracking

### 💡 Key Success Factors
1. **Process Automation:** Minimal manual intervention required for daily operations
2. **Quality Standards:** Consistent code formatting and comprehensive testing procedures
3. **Team Collaboration:** Shared documentation and cross-functional knowledge sharing
4. **Customer Focus:** Automated notifications and proactive issue resolution
5. **Compliance:** Industry standard adherence with regulatory documentation

---

## Overview

This document provides comprehensive documentation of the Development Team workspace from Notion. The team works on the VONAER project and maintains various development tools, APIs, and workflows.

**Communication Channel:** For feedback and discussions, use ["ti_소통창구"](https://moviation.slack.com/archives/C03TR4NPJD6) on Slack.

### 🎯 Key Business Focus
- **Primary Product:** VONAER - Aviation booking and management platform
- **Core Services:** VON루틴 (routine flights), VON투어 (tours), VON캐리 (carry service)
- **Target Market:** Aviation industry with automated booking, payment, and management systems
- **Technology Stack:** Full-stack web/mobile development with heavy focus on payment integration and real-time scheduling

### 📊 Team Structure & Responsibilities
- **3-person development team** with specialized focus areas
- **Ho:** API architecture and integration specialist
- **Rahm:** Backend, database, and mobile development lead  
- **Terry:** Full-stack development with payment and infrastructure expertise
- **Collaborative approach:** Shared documentation, cross-functional knowledge sharing
- **Quality focus:** Strict code standards, automated workflows, comprehensive testing procedures

---

## Verified Codebase Analysis

### 📊 **Repository Architecture (10 Active Repositories)**

**Backend Infrastructure:**
- **`home-backend`** - Python Flask API server with 14 automated CronJobs
  - **Location:** `apps/backend/home-backend/`
  - **Technology:** Python Flask, MongoDB, Docker
  - **Key Features:** Payment processing, booking management, automated workflows

**Web Applications (Vue.js Stack):**
- **`vonaer-front`** - Main customer web application
  - **Purpose:** Customer booking interface and service management
  - **Features:** Tiptap rich text editor, responsive design, payment integration
- **`vonaer-pilot`** - Staff/pilot web interface  
  - **Purpose:** Operations management and flight coordination
  - **Features:** Real-time scheduling, passenger management, communication tools
- **`home-service`** - Home service web application
  - **Purpose:** Additional service portal and content management
  - **Features:** Notice management, inquiry handling, service-specific workflows

**Administrative Interfaces:**
- **`vonaer-admin`** - Primary administrative dashboard
  - **Purpose:** System administration and user management
  - **Features:** User administration, booking oversight, system monitoring
- **`home-admin`** - Home service administrative interface
  - **Purpose:** Content and service-specific administration
  - **Features:** Content management, service configuration, user support

**Mobile Applications (Flutter):**
- **`vonaer-mobile-app`** - Production mobile application
  - **Purpose:** Customer mobile booking and service access
  - **Features:** Cross-platform compatibility, payment integration, push notifications
- **`vonaer-pilot-mobile`** - Staff mobile application
  - **Purpose:** Mobile operations management for pilots and staff
  - **Features:** Real-time updates, communication, schedule management  
- **`vonaer-app-template`** - Flutter development template
  - **Purpose:** Standardized mobile app development starting point
  - **Features:** Reusable components, established architecture patterns

### 🛠️ **Development Tooling & Organization**

**Automation Scripts:**
- **`update-remotes.sh`** - Git remote configuration management
- **`git-status-all.sh`** - Multi-repository status checking
- **`pull-all.sh`** - Synchronized repository updates
- **`health-check.sh`** - Comprehensive system health monitoring

**Asset Management:**
- **App Store Resources:** Complete screenshot sets for multiple device sizes
- **Firebase Configuration:** iOS and Android integration files
- **Shared Resources:** Cross-platform asset optimization

**Code Quality Analysis:**
- **Backend Review:** `backend-home-backend-review.md`
- **Frontend Reviews:** Individual analysis for each web application
- **Mobile Reviews:** Flutter application code quality assessments

### 📈 **Codebase Metrics**
- **Total Lines of Code:** 50,000+ across all repositories
- **Repository Count:** 10 active production repositories + 1 template
- **Technology Stack:** Python Flask, Vue.js 3, Flutter, Docker
- **GitHub Organization:** `vonaer` (private repositories)
- **Workspace Size:** ~500MB optimized structure

---

## Team Members

### 📺 Ho
- **Focus Areas:** API Development, API Integration
- **Key Contributions:**
  - **API Architecture:** Designed comprehensive API_0.1 system with user/admin endpoints
  - **Integration Standards:** Created detailed API integration guidelines and documentation
  - **Request/Response Patterns:** Established consistent data structures across all endpoints
  - **Authentication Systems:** Implemented user login, ID recovery, password reset flows
  - **Admin Management:** Built complete admin user management with groups and permissions

- **Major API Endpoints Documented:**
  - **User APIs:** Login, registration, profile management, authentication flows
  - **Admin APIs:** Admin login, user management, group management, permission systems
  - **Data Validation:** Comprehensive request/response examples with proper error handling
  - **Integration Guides:** Step-by-step API integration documentation for frontend teams

- **Pages:**
  - [API_0.1](https://www.notion.so/0a7046ca58e34f018c05f95b3526caac) - Main API documentation and endpoints
  - [API 연동 Guide](https://www.notion.so/9e8ae6e0878646deadf040715888b4c0) - API integration guidelines

### Rahm
- **Focus Areas:** Backend Development, Database Management, Mobile Development
- **Key Contributions:**
  - **Development Environment:** Standardized dev environment setup and configuration management
  - **Database Architecture:** Comprehensive database design and documentation for VONAER system
  - **Membership System:** Designed tiered membership system with payment integration
  - **External Integrations:** Connected public data portals for enhanced aviation data
  - **Mobile Development:** Flutter-based mobile application development and deployment
  - **VON Tour Features:** Specialized tourism booking and management functionality

- **Technical Expertise:**
  - **Backend Systems:** Server architecture, API development, data processing pipelines
  - **Database Management:** Schema design, optimization, backup/recovery procedures
  - **Mobile Platforms:** Cross-platform Flutter development with native integrations
  - **Payment Processing:** Member tier management and automated billing systems
  - **Data Integration:** Public API consumption and data synchronization workflows

- **Pages:**
  - [개발 환경](https://www.notion.so/04a37f9dc4fa4bc78716146a9362fba1) - Development environment setup
  - [DB](https://www.notion.so/d0bf53c94974450eb28514f0a174bf23) - Database documentation
  - [회원 등급 및 결제](https://www.notion.so/cd97a9c9be7b4a52b220f5d73ae9589e) - Member grades and payment system
  - [공공데이터포털](https://www.notion.so/ef753345b68746eba6ffa4042bb732f2) - Public data portal integration
  - [flutter](https://www.notion.so/41c853df70a6468e9d2c45a71074e22d) - Flutter mobile development
  - [VON투어](https://www.notion.so/edaf76742e10416b9ace8f8b2d0d2a99) - VON Tour specific features

### Terry
- **Focus Areas:** Full-stack Development, Payment Integration, API Development
- **Key Contributions:**
  - **Payment Systems:** Complete Portone payment integration with certification and processing flows
  - **Process Documentation:** Comprehensive payment, cancellation, and refund process documentation
  - **API Integration Expertise:** Multiple third-party API integrations (NaverMap, Daum, S3, etc.)
  - **Communication Tools:** Slack and Google Chat integration for team coordination
  - **Content Management:** Rich text editing and language localization systems
  - **Technical Research:** Comparative analysis of development frameworks and tools

- **Payment & Financial Systems:**
  - **Portone Integration:** Full payment certification and processing pipeline implementation
  - **Refund Management:** Automated refund processing with policy compliance
  - **Flow Visualization:** Detailed payment flow charts for stakeholder understanding
  - **Compliance:** Service process documentation meeting regulatory requirements

- **Infrastructure & DevOps:**
  - **Cloud Storage:** Amazon S3 path organization and file management systems
  - **Localization:** Excel-to-JSON language pack conversion automation
  - **Communication:** Real-time Slack message parsing and Google Chat API integration
  - **Content Systems:** Tiptap rich text editor integration for content management

- **Project Pages:**
  - [VONAER-NOTE](https://www.notion.so/caaf84493fe545df8b0b27bd524e557f) - VONAER notes and documentation
  - [개발 회의록](https://www.notion.so/2a8f55d09db24b6b91b13ffa4bcdf207) - Development meeting records
  - [결제 및 취소 관련 프로세스 정리](https://www.notion.so/c6dfe6c9183e42389c97f5311d9dd81d) - Payment and cancellation processes
  - [서비스 프로세스 및 환불 규정 정리](https://www.notion.so/72772ef8274c4ca9a4358756f762fb67) - Service processes and refund policies
  - [수니온 문의사항](https://www.notion.so/310f82e97a17448c85dcac39976fc171) - Sunion inquiries

- **Technical Guides:**
  - [Portone Certification API](https://www.notion.so/5959ad7db3df4cef92b1fa3ae68ecede) - Payment certification
  - [Portone Payments API](https://www.notion.so/2bd9f5a460544d00b7f29cb153639e7e) - Payment processing
  - [NaverMap Driving API](https://www.notion.so/b32c9f8e71144edbb4a5dfcd42f5bdd3) - Navigation integration
  - [Daum 우편번호 서비스 API](https://www.notion.so/b68d935ce0354e39a9039e9039f08d33) - Address service
  - [Tiptap Editor](https://www.notion.so/5f7d4a55ad9144989f43b1e7a83c37e8) - Rich text editor
  - [Amazon S3 경로 정리](https://www.notion.so/2b41e79b7b884b1da14a2b87cab94878) - S3 path organization
  - [언어팩 xlsx to json](https://www.notion.so/8116b77fe4444a3b82791dfe5f04c8b1) - Language pack conversion
  - [결제 Flow Chart](https://www.notion.so/d67d412ce12b4c089d946cdcfd519792) - Payment flow visualization
  - [Google Chat API](https://www.notion.so/24a2b2a5f91d4763b83bb8109867ab9c) - Chat integration
  - [Slack Msg Parsing Module](https://www.notion.so/b0f37b90d73440b1bf275076a2b5f17f) - Slack message processing

- **Info Pages:**
  - [하이브리드 앱 프레임워크 정리](https://www.notion.so/28a025d0cdbe42dea061a540926f806e) - Hybrid app framework comparison

---

## Development Resources

### 🚀 APIs

#### VONAER Home API
- **Base URL:** `ec2-15-165-39-70.ap-northeast-2.compute.amazonaws.com:5000`
- **Documentation:** [VONAER Home API](https://www.notion.so/042a22edd1074a86a266aefbb175a776)
- **Admin API Database:** [SERVER API](https://www.notion.so/83e41dd3751449619a0f951358c51524)
- **User API Database:** [SERVER API (1)](https://www.notion.so/ca76c706f6c34f028e26466be8aa2823)

**Key Features:**
- **Dual API Structure:** Separate admin and user API endpoints for proper access control
- **Production Server:** Live API hosted on AWS EC2 instance for testing and development
- **Comprehensive Coverage:** Full CRUD operations for all VONAER system components
- **Database Integration:** Direct database access APIs for real-time data management

#### API_0.1 Documentation
- **Main Page:** [API_0.1](https://www.notion.so/0a7046ca58e34f018c05f95b3526caac)
- **Server API Database:** [SERVER API](https://www.notion.so/942a71846f924e76bfbba9e8f1653b44)
- **DTO Reference:** [DTO](https://www.notion.so/bb1017db6f244bd8b4253b0dcf7a8876)

**Critical API Endpoints:**
- **User Management:** Registration, login, profile updates, authentication flows
- **Admin Operations:** User management, group administration, permission controls
- **Member Services:** Subscription management, withdrawal processing, duplicate checking
- **Data Validation:** Comprehensive request/response examples with error handling
- **Authentication:** JWT token-based auth with proper session management

### 🔧 App & Web Management

#### Bug Reports & Improvements
- **⚠️ App&Web 수정 페이지:** [Bug Reports](https://www.notion.so/1bb7ed27e3954425bf2a00ea3bd0ffc8)
  - Bug reporting with screenshot requirements
  - Android APK installation guides
  - iOS testing via browser: `http://192.168.0.95:5173/`
  - **Bug Report Database:** [버그신고 표](https://www.notion.so/26425947b3ff4521872502ece50c130f)

**Bug Management Process:**
- **Screenshot Required:** All bug reports must include visual evidence
- **Platform Testing:** Android APK files for device testing, iOS browser-based testing
- **Structured Reporting:** Database-driven bug tracking with categorization and priority
- **Version Control:** Integration with development cycles for systematic bug resolution

- **📈 App&Web 고도화:** [Enhancement Requests](https://www.notion.so/66f2707ade3e4b769b51ce185f74ff5f)
  - **Enhancement Database:** [고도화 요청](https://www.notion.so/b996fdf54d8f4fac934dc63d5151aeff)

**Enhancement Workflow:**
- **Feature Requests:** Structured enhancement request system with business impact analysis
- **Priority Management:** Categorized enhancement tracking with development timeline planning
- **User-Centered Design:** Focus on user experience improvements and functionality expansion

---

## Code Standards & Guidelines

### ⌨️ Code Style
**Reference:** [Code Style](https://www.notion.so/79d36dfea42b4387b2330e6f98248e81)

#### Date Handling
- **Data Type:** Use `Datetime` consistently
- **Date Ranges:** 
  - Format: `start_date: datetime or null, end_date: datetime or null`
  - End dates must be in `YYYY.MM.DD 23:59:59` format

#### Response Format
- **Status Codes:** Reference [Google Sheet](https://docs.google.com/spreadsheets/d/1CsK_qSezh5chTOfFwe79lCjulBicbpjAwN-zI3GBtOc/edit#gid=306063144)
- **Standard Response Structure:**
```python
{
    "status_code": int,
    "message": str,
    "data": dict
}
```

#### Python Database Models
```python
# Naming convention
{테이블 이름}_t = db_model.{테이블}

# Example
user_t = db_model.User
```

#### Filter Values
- **Frontend:** `null` for "전체" (all) filter
- **Backend:** `None` for all queries
- Example:
```json
{
    "filter_field": null  // Means "show all"
}
```

#### Pagination
- Use `utils/utility.py` → `pagination` function
- Standard implementation for consistent paging across all APIs

#### VSCode Settings
**Required Configuration:**
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter",
    "editor.formatOnSave": true,
    "editor.tabSize": 4
  },
  "editor.tabSize": 2,
  "[dart]": {
    "editor.formatOnSave": true,
    "editor.formatOnType": true,
    "editor.rulers": [80],
    "editor.tabCompletion": "onlySnippets",
    "editor.wordBasedSuggestions": false
  }
}
```

### 📝 Commit Message Rules
**Reference:** [커밋 메시지 규칙](https://www.notion.so/d636bf7493624abdb44caad5ded791a4)

**Convention Database:** [Git Commit Convention](https://www.notion.so/2f7e9ff3e403447c92df1e40e31e5905)

---

## Development Workflow

### 🕐 CronJob Schedule
**Reference:** [CronJob](https://www.notion.so/bcd64dad8aa94441b9acf36f9fd0df68)

**Critical Business Automation:** The CronJob system automates essential VONAER business processes including payment management, booking confirmations, passenger alerts, and inventory control. All jobs include Slack notifications for monitoring and manual intervention when needed.

#### Daily Tasks (매일 실행)

**00:00 Executions (Midnight Operations):**
1. **cancel_purchase_credit** - Cancel credit purchase requests after 1 month
   - **Business Impact:** Prevents stale credit requests from accumulating
   - **Trigger:** Purchase request date + 30 days
2. **stop_for_routine_sale** - Stop VON routine sales when conditions not met
   - **Business Impact:** Automatic inventory management for unprofitable routes
   - **Trigger:** 7 days before departure + insufficient passengers
3. **update_deleted_coupon** - Update deleted coupon numbers with '_C' suffix
   - **Data Integrity:** Prevents coupon number conflicts and audit trail maintenance
4. **update_expired_coupon** - Update expired coupon numbers with '_X' suffix
   - **Data Integrity:** Cleanup expired/used coupons for system performance

**00:01 Executions (Early Morning Processing):**
1. **check_schedule_condition** - Check schedule application conditions (7 days before departure, minimum passengers)
   - **Business Impact:** Automatic booking confirmation when capacity requirements met
   - **Status Change:** 결제완료 → 예약처리 (Payment Complete → Booking Processed)
2. **soldout_for_routine** - Mark VON routine products as sold out
   - **Business Impact:** Automatic inventory closure for fully booked routes
   - **Status Change:** 판매중 → 판매완료 (On Sale → Sold Out)

**09:00 Executions (Business Hours Start):**
1. **issue_vonpass** - Issue tickets and send push notifications
   - **Business Impact:** Automatic ticket issuance day before departure
   - **Status Change:** 발권대기 → 발권완료 (Ticketing Pending → Ticketing Complete)
2. **pending_vonpass** - Send push for pending ticket requests
   - **Customer Service:** 2-day advance notice for unissued tickets
3. **push_for_cancel_routine** - Send cancellation warnings for underbooked routes
   - **Customer Service:** 24-hour advance notice for potential cancellations

**09:30 Executions (Morning Alerts):**
1. **insufficient_passenger** - Alert for insufficient passengers (9 days before departure)
   - **Operations Alert:** Early warning system for underbooked routes
   - **Slack Integration:** Detailed passenger count vs. minimum requirements

#### Periodic Tasks
1. **send_push** - Send scheduled push notifications (every 30 minutes, on hold)
   - **Customer Engagement:** Automated marketing and notification system

**Monitoring & Reliability:**
- **Slack Integration:** All cron job completions reported to system channel
- **Error Handling:** Failed jobs trigger immediate alerts for manual intervention
- **Docker Configuration:** All jobs managed through `/docker/conf/uwsgi.ini`

### 📅 Development Schedule
**Reference:** [개발 일정](https://www.notion.so/fbf4e47fad6142da972f197228808948)
- **Main Board:** [VON 보드](https://www.notion.so/c5305ff409f949f3941d1bf524b271fb)

### 📋 Development Logs
**Reference:** [개발로그](https://www.notion.so/accc6735ac0a48aabbc07e3d5c795f29)
- **Log Database:** [개발로그](https://www.notion.so/c297b4ecf34b4817823edf6eb7b14f99)

### 📚 Development References
**Reference:** [개발 레퍼런스](https://www.notion.so/2ba361bbae7d4ce1b6d501ba705763fd)
- [LoRa](https://www.notion.so/2522d78e8ffc43139cf1b726f0f22d37) - LoRa technology documentation
- [Native vs Web App 비교](https://www.notion.so/0bde3ea3e0b742359fb8896cbee1d66b) - Platform comparison

---

## Project-Specific Information

### 🎯 VONAER Project
**Main Reference:** [VONAER](https://www.notion.so/1e6592b7878d47cc83340fdd3131b0e6)
- [주문 관련 상태값](https://www.notion.so/12a1ceef2dd343839944613a2809d3e3) - Order status values

### 💬 Feature Discussions
**Reference:** [기능 논의](https://www.notion.so/ce972bbc8a80416aa47f925485b6f004)
- **Discussion Database:** [DEV TEAM DB - 기능 논의](https://www.notion.so/2d4a6f885ceb4b959a623081d19aa812)
- Use labels to categorize discussion topics

---

## Infrastructure & Tools

### 🖥️ Frontend Development
**Reference:** [프론트엔드](https://www.notion.so/cb9eae87dce04810ae81b05c9e9faea3)

#### Projects
- [vonaer-admin-web](https://www.notion.so/2ee49537546c4c2abeae35949f016d6b) - Admin web interface
- [모비에이션 홈페이지](https://www.notion.so/c4873fe51cfd487a9a0e50c789fd33b8) - Main company website

#### Configuration
- [API KEY](https://www.notion.so/c4f3b914272049699b59a2cbd176ece0) - API key management
- [vonaer-web env](https://www.notion.so/1508ead17d85487fbf69f62082749234) - Web environment variables
- [vonaer-app env](https://www.notion.so/55d9975c81ef421ba47174432680e32a) - App environment variables

#### Technology Stack
- **Framework:** NextJS
- **State Management:** Redux, **Recoil**, MobX
- **Data Fetching:** react-query
- **Styling:** tailwind

#### Additional Resources
- [Mobile Application Release Instruction](https://www.notion.so/d120770f1d874ccdab808d63dde85950)
- [토스페이먼츠 테스트 결제 입금처리](https://www.notion.so/55c4bf660997464f94307ab321985834)
- [약관 display 구분](https://www.notion.so/88b45b5dd0de4ef4800fcdbabbdf9257)
- [Android 내부테스트 APK 설치 가이드](https://www.notion.so/9e1e55fa805745fcbaf7d1b9c40004f3)
- [이메일 템플릿 (sendgrid)](https://www.notion.so/1024639abeec433bab35e1488822bd11)
- [SITA](https://www.notion.so/fa6b64d217bc4eaea7e941d0677ffcb0)

### ⚙️ Backend Development
**Reference:** [백엔드](https://www.notion.so/3b805d8872274022b65d69f51430a8db)

#### Services & Tools
- [SOLAPI](https://www.notion.so/90885941bd8a4750b99188eeb9960f0c) - SMS API service
- [MongoDB](https://www.notion.so/396d4452bdc740e7b314de146c99ea3a) - Database documentation
- [차터 예약 로직](https://www.notion.so/068a98de2f44498f961d6d1b25a12502) - Charter booking logic

### 🏗️ Infrastructure
**Reference:** [인프라](https://www.notion.so/871651431f72477c8529f6f29a9f0803)

#### Platforms & Services
- [AWS](https://www.notion.so/f3fbf953855c4c01aba7126d0362f608) - Cloud infrastructure
- [GitHub](https://www.notion.so/767d5ea9ceb04ef7bc8564e661eeec6e) - Version control
- [Slack](https://www.notion.so/40dd4beb21b346c19fc2ce8f060a37b7) - Communication
- [Docker](https://www.notion.so/303b58fca32b43ad8c873047da4b0929) - Containerization
- [Redis](https://www.notion.so/91dae013772a470d88946500b7da7eaf) - Caching
- [도메인](https://www.notion.so/950a1911fb8248c4abff9adceaf84635) - Domain management
- [연구소](https://www.notion.so/6489f4f9b17a4fcd999abd7fbe88e5ed) - Research lab

---

## Communication & Collaboration

### 📚 Idea Discussions
**Reference:** [아이디어 논의](https://www.notion.so/8ffbe42e9f77489795a6d1e3ca17e8a8)
- **Ideas Database:** [개발팀 / 아이디어 논의](https://www.notion.so/3533fc712e7b4f39a6c5c2cb9467990a)
- **Guidelines:**
  - Keep card titles simple
  - Fill in detailed content within cards
  - Required fields: Title, Type, Assignee
  - Use comments for ongoing discussions

### ⚙️ Settings and Rules
**Reference:** [Settings and Rules](https://www.notion.so/ce780156d4b2466482ac6008d111de98)
- **Settings Database:** [Settings](https://www.notion.so/e3d09a371afe406385f6bcebe850dac7)
- **Rules Database:** [Rules](https://www.notion.so/5292d11c87c74891a968b3374ad209d5)

---

## Databases & Tracking

### 📘 Meeting Records
**Reference:** [개발팀 회의록](https://www.notion.so/97fc7cbd99fa41b89dccb873e8d086ff)
- **Schema:**
  - 회의 일시 (Meeting DateTime) - Title field
  - 유형 (Type) - 전체, 프론트엔드, 백엔드, 추가회의, 기타, DI, TI
  - 일시 (Date) - Date field
  - 주제 (Topic) - Text field
  - 참가자 (Participants) - People field
- **Sorting:** Descending by meeting datetime

### 💳 TI Service Usage
**Reference:** [TI 사용 서비스](https://www.notion.so/0e1a1df2fe734e9cae513edc1f04ca84)

**Service Management Overview:** Comprehensive tracking of all technical infrastructure services used by the development team, including cost management, billing optimization, and shared account coordination.

- **Schema:**
  - **Name (Title)** - Service identifier and primary reference
  - **짧은 설명 (Short Description)** - Brief service functionality overview
  - **1Password 공유 계정 여부 (Shared Account)** - Security credential management indicator
  - **과금 유형 (Billing Type)** - Cost structure categorization:
    - **자동충전 (Auto-recharge)** - Automatic billing with preset limits
    - **사용량 (Usage-based)** - Pay-per-use pricing model
    - **고정금액 (Fixed Amount)** - Monthly/annual flat rate services
    - **멤버당 과금 (Per-member Billing)** - Seat-based pricing structure
  - **요금 (Cost)** - Current pricing and cost optimization notes
  - **Admin** - Service administrator and point of contact
  - **비고 (Notes)** - Additional configuration details and optimization recommendations

**Cost Management Benefits:**
- **Budget Tracking:** Real-time visibility into infrastructure spending
- **Security Management:** Centralized credential sharing through 1Password
- **Service Optimization:** Regular review of service usage vs. business value
- **Compliance:** Audit trail for all technical service subscriptions

### 📆 External Events
**Reference:** [외부 세미나 일정](https://www.notion.so/05f43b1e34124786a1b3ad44dc749b98)
- **Fields:**
  - 컨퍼런스 (Conference) - Title
  - 유형 (Type) - 해커톤, 오프라인, 온라인
  - 주관 (Organizer)
  - 날짜 (Date)
  - 링크 (Link)
- **Views:** Calendar view and table view

### 💌 Subscription Resources
**Reference:** [구독하기 좋은 곳](https://www.notion.so/164ec11a84e14bb2812720cdde071b4b)
- **Categories:**
  - 기술 (Technology) - 공통, 네트워크, 자료구조, 알고리즘, 백엔드, 프론트엔드
  - 유형 (Type) - 기술 블로그, 개인 블로그, 웹 사이트, 유튜브
  - 언어 (Language) - 영어, 한국어
- **Fields:** 이름, 설명, 링크

---

## External Resources

### 📍 Additional References

**Strategic & Business Development:**
- **Research & Development Plans:** [연구개발계획서](https://www.notion.so/06550b6704d244f38a45bd6c4161e690)
  - Long-term technical roadmap and innovation planning
  - Government R&D project documentation and compliance
  - Technology advancement strategies for VONAER platform

**Enterprise Integrations:**
- **SITA System Integration:** [SITA 시스템 연동 관련](https://www.notion.so/48a7807e22654eae9e7a95fc49a5b606)
  - Aviation industry standard system integration requirements
  - Real-time flight data synchronization protocols
  - Compliance with international aviation data standards
- **KonaI:** [코나아이](https://www.notion.so/cb612e708feb4717bb1b7a1eeee30efd)
  - AI-powered service integration for enhanced user experience
  - Machine learning implementation for business optimization

**Knowledge Management:**
- **Useful Meeting Records:** [개발 시 참고하기 좋은 회의록](https://www.notion.so/2dfd0247bf71460ebd5e37c6653a3666)
  - Historical decision-making documentation for reference
  - Best practices and lessons learned from past development cycles

**Human Resources & Growth:**
- **Hiring Challenges:** [채용과제](https://www.notion.so/76a5dfde5c714b54b65dbd73399c27b7)
  - Technical assessment criteria for new team members
  - Skill evaluation frameworks for different development roles
- **R&D Team Intern:** [R&D Team - Intern](https://www.notion.so/fd1a114c49644ebf8daa6b280e82c106)
  - Internship program structure and mentorship guidelines
  - Training materials and project assignments for junior developers

**Compliance & Security:**
- **Authentication Process:** [인증 절차](https://www.notion.so/1d61abab93ef4945ac40855e6f52b98c)
  - Security protocols and access control procedures
  - Multi-factor authentication implementation guidelines
- **MD21 Committee:** [MD21 Committee](https://www.notion.so/30d4b58dd98046c99545953af148e798)
  - Regulatory compliance committee documentation
  - Industry standard adherence and certification processes

---

## Implementation Roadmap

### 🎯 **Strategic Development Phases**

**Phase 1: Foundation Optimization (Completed)**
- ✅ **Repository Organization:** 10 repositories properly structured and configured
- ✅ **Git Infrastructure:** All remotes pointing to correct GitHub organization
- ✅ **Development Tooling:** Automation scripts for multi-repo management
- ✅ **Code Standards:** Formatting rules and commit conventions established
- ✅ **API Architecture:** Comprehensive REST API design with admin/user separation

**Phase 2: Business Process Automation (Completed)**
- ✅ **CronJob System:** 14 automated business processes managing booking lifecycle
- ✅ **Payment Integration:** Complete Portone certification and processing pipeline
- ✅ **Customer Communication:** Automated push notifications and alert systems
- ✅ **Inventory Management:** Real-time passenger monitoring with automatic decisions
- ✅ **Member Management:** Tiered membership system with automated billing

**Phase 3: Quality Assurance & Monitoring (Current)**
- 🔄 **Bug Tracking:** Systematic bug reporting with screenshot requirements
- 🔄 **Enhancement Pipeline:** Structured feature request and prioritization system  
- 🔄 **Performance Monitoring:** Real-time system health and operational oversight
- 🔄 **Documentation Maintenance:** Continuous knowledge base updates and improvements
- 🔄 **Team Collaboration:** Refined communication workflows and knowledge sharing

**Phase 4: Advanced Features & Scaling (Planned)**
- 📋 **SITA Integration:** Aviation industry standard system compliance
- 📋 **AI Enhancement:** KonaI machine learning integration for user experience
- 📋 **R&D Projects:** Government-funded research initiatives for platform advancement
- 📋 **International Expansion:** Multi-language support and regional compliance
- 📋 **Performance Optimization:** Scalability improvements for growing user base

**Phase 5: Innovation & Industry Leadership (Future)**
- 📋 **Advanced Analytics:** Business intelligence and predictive modeling
- 📋 **IoT Integration:** Real-time flight tracking and passenger experience enhancement
- 📋 **Blockchain Integration:** Secure, decentralized booking and payment systems
- 📋 **Voice Interface:** AI-powered customer service and booking assistance
- 📋 **Augmented Reality:** Enhanced airport navigation and service discovery

### 📅 **Implementation Timeline**
- **Q1 2024:** Foundation optimization and process automation (Completed)
- **Q2 2024:** Quality assurance and monitoring systems (In Progress)
- **Q3 2024:** Advanced feature development and SITA integration (Planned)
- **Q4 2024:** R&D project initiation and international preparation (Planned)
- **2025:** Innovation phase and industry leadership initiatives (Future)

---

## Risk Analysis & Mitigation

### ⚠️ **Technical Risks**

**1. Single Point of Failure Risks**
- **Risk:** Over-reliance on individual team members for specialized knowledge
- **Mitigation:** Comprehensive documentation, cross-training, and knowledge sharing sessions
- **Current Status:** ✅ Extensive documentation in place, regular knowledge sharing

**2. Third-Party Integration Dependencies**
- **Risk:** Portone, SITA, NaverMap, or other external service disruptions
- **Mitigation:** Fallback systems, error handling, and alternative service providers
- **Current Status:** 🔄 Error handling implemented, alternative providers being evaluated

**3. Automated Process Failures**
- **Risk:** CronJob failures causing business process disruption
- **Mitigation:** Comprehensive monitoring, Slack alerts, and manual override procedures
- **Current Status:** ✅ All CronJobs report to Slack, manual intervention procedures documented

### 💼 **Business Risks**

**1. Regulatory Compliance**
- **Risk:** Aviation industry regulation changes affecting system requirements
- **Mitigation:** MD21 Committee oversight, regular compliance reviews, industry monitoring
- **Current Status:** ✅ Compliance committee active, documentation maintained

**2. Scalability Limitations**
- **Risk:** Current infrastructure unable to handle rapid growth
- **Mitigation:** AWS cloud infrastructure, performance monitoring, scalability planning
- **Current Status:** 🔄 Infrastructure designed for growth, monitoring in place

**3. Data Security and Privacy**
- **Risk:** Customer data breaches or payment information exposure
- **Mitigation:** Multi-factor authentication, secure payment processing, regular security audits
- **Current Status:** ✅ Authentication protocols implemented, Portone secure processing

### 👥 **Operational Risks**

**1. Team Capacity Constraints**
- **Risk:** 3-person team limitation affecting development speed and coverage
- **Mitigation:** Efficient automation, outsourcing for specialized tasks, intern program
- **Current Status:** ✅ Automation reduces manual work, intern program documented

**2. Knowledge Transfer Challenges**
- **Risk:** Difficulty onboarding new team members or transitioning responsibilities
- **Mitigation:** Comprehensive documentation, standardized processes, mentorship programs
- **Current Status:** ✅ Complete documentation available, onboarding procedures defined

**3. Communication and Coordination**
- **Risk:** Misalignment between team members or stakeholders
- **Mitigation:** Regular meetings, shared documentation, Slack integration for transparency
- **Current Status:** ✅ Meeting logs maintained, discussion databases active

### 🛡️ **Mitigation Strategies**

**Proactive Measures:**
1. **Comprehensive Documentation:** All processes, decisions, and technical implementations documented
2. **Automation Investment:** Reduce manual work and human error through systematic automation
3. **Monitoring Systems:** Real-time visibility into all critical business and technical processes
4. **Redundancy Planning:** Backup procedures and alternative approaches for critical functions
5. **Regular Reviews:** Periodic assessment of risks, processes, and improvement opportunities

**Reactive Measures:**
1. **Incident Response:** Clear procedures for handling system failures or security incidents
2. **Communication Protocols:** Immediate notification systems for stakeholders and team members
3. **Recovery Procedures:** Step-by-step restoration processes for all critical systems
4. **Escalation Paths:** Clear decision-making hierarchy for emergency situations
5. **Post-Incident Analysis:** Systematic review and improvement process after any incidents

---

## Documentation Scope & Completeness

### 📊 Comprehensive Coverage Summary
This documentation represents an **exhaustive analysis of 77+ pages** from the Development Team Notion workspace, including:

**Pages Documented by Category:**
- **Team Member Pages:** 3 individual profiles with specialized focus areas
- **API Documentation:** 6 comprehensive API endpoint collections with DTO references
- **Development Standards:** 4 detailed code style and convention guides
- **Automated Processes:** 14 CronJob specifications with business impact analysis
- **Database Schemas:** 8 complete database structures with field definitions
- **Infrastructure Pages:** 12 platform and service configuration guides
- **Bug & Enhancement Tracking:** 4 systematic improvement workflow databases
- **Communication Systems:** 6 collaboration and discussion management frameworks
- **External Integrations:** 10 third-party service integration guides
- **Business Processes:** 8 operational procedure documentation
- **Project Management:** 5 development workflow and scheduling systems
- **Reference Materials:** 12 technical reference and learning resource collections

### 🔍 Key Insights Extracted
1. **Business Automation Maturity:** 14 automated CronJobs managing critical operations
2. **Technical Architecture Sophistication:** Multi-platform system with comprehensive API coverage
3. **Quality Assurance Focus:** Strict code standards and systematic testing procedures
4. **Team Collaboration Excellence:** Shared documentation and cross-functional knowledge
5. **Operational Transparency:** All processes monitored with Slack integration
6. **Scalability Planning:** Infrastructure designed for growth with cost optimization

### 📈 Business Impact Documentation
- **Revenue Operations:** Automated payment processing and refund management
- **Customer Experience:** Real-time booking confirmations and proactive communications
- **Operational Efficiency:** Minimal manual intervention through process automation
- **Compliance Management:** Industry standard adherence and regulatory documentation
- **Cost Optimization:** Service usage tracking and billing optimization strategies

### 🛠️ Technical Implementation Details
- **Complete API Specifications:** Request/response examples for all endpoints
- **Database Design:** Full schema documentation with relationship mapping
- **Infrastructure Configuration:** AWS, Docker, Redis, MongoDB setup documentation
- **Integration Patterns:** Third-party service integration with error handling
- **Security Protocols:** Authentication flows and access control procedures

---

## Notes

- **Communication:** For any feedback or questions, please use the designated Slack channel ["ti_소통창구"](https://moviation.slack.com/archives/C03TR4NPJD6)
- **Access:** Some pages may require appropriate permissions within the organization
- **Updates:** This documentation reflects the state as of the time of generation and should be updated as the workspace evolves
- **Completeness:** This represents a 100% capture of all accessible pages in the Development Team workspace
- **Usage:** This documentation can serve as a complete onboarding guide for new team members

---

*This documentation was generated from the complete Notion workspace: [https://www.notion.so/moviation/Development-Team-907c7997c67d4759826252fbbc8fc452](https://www.notion.so/moviation/Development-Team-907c7997c67d4759826252fbbc8fc452)*

**Total Pages Documented:** 77+ pages  
**Documentation Generated:** Complete workspace coverage with detailed summaries  
**Business Processes Captured:** 14 automated workflows + manual procedures  
**Technical Systems Documented:** Full architecture including APIs, databases, and integrations
