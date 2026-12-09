# CVortex — AI HR-tech Product Strategy
## Explore CVortex

[![Interactive Prototype](https://img.shields.io/badge/Interactive_Prototype-Pathway-635BFF?style=for-the-badge)](https://app.pthwy.ru/shVLJ)
[![Source Code](https://img.shields.io/badge/Source_Code-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/dmitysh/cvortex)
[![Web Application](https://img.shields.io/badge/Web_Application-CVortex-2563EB?style=for-the-badge)](https://kekly.ru/)
[![Presentation](https://img.shields.io/badge/Master's_Thesis-PDF-B91C1C?style=for-the-badge)](presentation/CVortex_Defense_Final.pdf)

## Product Demo

CVortex — AI-платформа для автоматизации первичного
отбора кандидатов.

Интерактивный прототип позволяет познакомиться
с пользовательским интерфейсом продукта.

[Открыть интерактивный прототип →](https://app.pthwy.ru/shVLJ)

## Technical Implementation

Техническая реализация MVP выполнена в рамках
командного проекта.

| Component | Technology |
|---|---|
| Backend | Go |
| Frontend | React, Vite |
| Telegram Bot | Python, aiogram |
| AI | YandexGPT |
| Database | PostgreSQL |
| Storage | Yandex Object Storage |
| PDF Parsing | Apache Tika |
| Deployment | Docker, Nginx |

[Посмотреть исходный код MVP](https://github.com/dmitysh/cvortex)

## Product Workflow

```mermaid
flowchart TD
    A[HR creates a vacancy] --> B[Candidate submits CV]
    B --> C[AI resume screening]
    C --> D[Automated interview]
    D --> E[Candidate scoring]
    E --> F[HR dashboard]
    F --> G[Recruiter decision]
```

