# Андрей Зефиров
## Geospatial AI & GIS Solutions Architect | LiDAR | Photogrammetry | Enterprise GIS

**Архитектор геопространственных систем · Technical Lead · R&D**

Пермь, Россия · Удалённая работа и командировки  
Email: zefirov_andrey@ya.ru · Портфолио: [Habr Career](https://career.habr.com/andronzz)

[Русская версия](#профессиональный-профиль) · [English profile](#english-summary)

---



## Направления экспертизы

Подробные технические страницы с архитектурными схемами, рабочими процессами, технологическим стеком и инженерными задачами:

| Направление | Содержание |
|---|---|
| [Geospatial AI & Distributed GIS Architecture](directions/geospatial-ai-architecture.md) | Архитектура платформ, микросервисы, очереди, хранилища и вычислительные workers |
| [LiDAR Processing & Point Cloud Engineering](directions/lidar-processing.md) | LAS/LAZ, PDAL, SMRF, DTM, HAG и геометрические признаки |
| [UAV Photogrammetry & GNSS Geodesy](directions/uav-photogrammetry-geodesy.md) | RTK/PPK/PPP, RTKLIB, gLAB, OpenDroneMap и контроль точности |
| [Geospatial Machine Learning](directions/geospatial-machine-learning.md) | Myria3D, RandLA-Net, подготовка датасетов, обучение и inference |
| [Enterprise GIS & Digital Twins](directions/enterprise-gis-digital-twins.md) | PostGIS, GeoServer, OGC, корпоративные ГИС и 3D/4D-модели |

---

## Профессиональный профиль

Архитектор ГИС и инженер геопространственных решений с **20-летним опытом** разработки и развития корпоративных геоинформационных систем для энергетики, нефтегазовой отрасли и инфраструктурных проектов.

Работаю на пересечении **Enterprise GIS, Geospatial Data Engineering, LiDAR, UAV Photogrammetry и Machine Learning**. Сочетаю архитектурное проектирование крупных корпоративных платформ с практической разработкой вычислительных конвейеров обработки пространственных данных.

Ключевая специализация — полный технологический цикл геопространственных решений: от геодезической подготовки исходных данных и фотограмметрии до обработки облаков точек, подготовки обучающих выборок, обучения ML-моделей, инференса и интеграции результатов в ГИС.

**Профессиональные роли:** Geospatial AI Architect · GIS Solutions Architect · Technical Lead · LiDAR / Geospatial Data Engineer.

## Ключевые компетенции

| Область | Практическая экспертиза |
|---|---|
| Enterprise GIS Architecture | Архитектура корпоративных ГИС, пространственные БД, геосервисы, миграция legacy-платформ, масштабирование для 1000+ пользователей |
| Geospatial Data Engineering | Python, ETL, GDAL/OGR, FME, GeoPandas, автоматизация обработки растровых и векторных данных |
| LiDAR Processing | LAS/LAZ, PDAL, LASpy, ASPRS, фильтрация, классификация, DTM/DSM, HAG, геометрические признаки облаков точек |
| UAV Photogrammetry | OpenDroneMap, OpenSfM, OpenMVS, ортофотопланы, DSM/DTM, плотные облака точек |
| Geodesy | RTK, PPK, PPP, RTKLIB, gLAB, обработка GNSS-наблюдений и подготовка геопривязки фотограмметрических проектов |
| Geospatial ML | Myria3D, RandLA-Net, PyTorch, PyTorch Lightning, подготовка датасетов, обучение, валидация, инференс и постобработка point-cloud моделей |
| Backend & Distributed Processing | Python, Celery, Redis, очереди задач, микросервисная архитектура, асинхронная обработка |
| Spatial Infrastructure | PostgreSQL, PostGIS, MinIO / S3, Docker, Linux, WSL, CI/CD |
| Web GIS & 3D | GeoServer, OGC WMS/WFS/WMTS, MapLibre GL JS, OpenLayers, CityJSON |

## Избранные проекты

### 1. Geospatial AI для мониторинга воздушных линий электропередачи — НИОКР для ПАО «Россети»

**Роль: архитектор решения и ведущий разработчик R&D-пайплайна.**

Разработка технологической платформы обработки данных аэросъёмки и LiDAR для обследования протяжённых инфраструктурных объектов и автоматизированного анализа объектов и дефектов ЛЭП.

**Геодезия и фотограмметрия**
- Обработка GNSS-данных с использованием RTK, PPK и PPP: RTKLIB, rnx2rtkp, gLAB.
- Подготовка координат центров камер и коррекция смещения между антенной GNSS и камерой.
- Формирование геопривязки фотограмметрических проектов.
- Автоматизированная фотограмметрическая обработка в OpenDroneMap: OpenSfM, OpenMVS, ортофотопланы, DSM/DTM и облака точек.

**LiDAR preprocessing**
- Обработка LAS/LAZ через PDAL.
- Разделение облаков точек на рабочие фрагменты, проверка и подготовка RGB.
- Выделение ground-класса, построение DTM и расчёт Height Above Ground (HAG).
- Вычисление геометрических характеристик: Linearity, Planarity, Verticality.
- Подготовка унифицированных наборов признаков для ML.

**Архитектура производственного конвейера**
- Разделение эталонной R&D-логики, переиспользуемой Python-библиотеки и Celery-воркеров.
- Упаковка вычислительной логики в Python wheel.
- Асинхронное выполнение этапов через Celery и Redis с выделенными очередями задач.
- PostgreSQL/PostGIS для пространственных и операционных данных.
- MinIO (S3) для хранения исходных и производных материалов.
- Docker-контейнеризация вычислительного окружения.

**ML: полный цикл подготовки данных, обучения и инференса**
- Реализация полного ML-контура для классификации облаков точек: подготовка и разметка обучающих данных, формирование признаков, обучение моделей, валидация, инференс и постобработка предсказаний.
- Работа с архитектурами point-cloud deep learning, включая Myria3D и RandLA-Net.
- Подготовка признаков LiDAR: HAG, Linearity, Planarity, Verticality, RGB и Intensity.
- Подготовка обучающих выборок, настройка классов и sampling/oversampling для работы с дисбалансом данных.
- Обучение и оценка моделей на отложенных данных с анализом метрик качества.
- Применение обученных моделей для инференса на новых облаках точек и последующая обработка результатов классификации.

**Технологии:** Python 3.12, PDAL 2.9.3, GDAL 3.12, LAS/LAZ, RTKLIB, gLAB, OpenDroneMap, PyTorch, Myria3D, RandLA-Net, Celery, Redis, PostgreSQL/PostGIS, MinIO, Docker.

### 2. Цифровой двойник города Иннополис

**Роль: тимлид ГИС-направления. Проект прошёл государственную приёмку в 2025 году.**

Проектирование и развитие геоинформационной составляющей платформы цифрового двойника.

- Проектирование централизованного хранилища пространственных данных на PostgreSQL/PostGIS.
- Интеграция векторных данных CAD и Shapefile, ортофотопланов и 3D-моделей CityJSON.
- Разработка ETL-конвейеров на FME и Python с использованием GDAL и Pandas.
- Настройка публикации геоданных через GeoServer и OGC WMS/WFS.
- Реализация интерактивной веб-картографии и 3D-визуализации на MapLibre GL JS.
- Координация ГИС-направления и интеграции пространственных данных.

### 3. Промышленный пайплайн обработки данных БПЛА — ООО «Газпром ВНИИГАЗ»

**Роль: разработчик решения.**

Разработка автоматизированного конвейера геодезической и фотограмметрической обработки данных БПЛА для мониторинга газовой инфраструктуры.

- Геодезическая обработка GNSS-данных с RTKLIB: PPK/PPP.
- Автоматизация фотограмметрии на OpenDroneMap.
- Docker-контейнеризация и воспроизводимое окружение обработки.
- Подготовка ортофотопланов и цифровых моделей рельефа.
- **Достигнутая планово-высотная точность конечных продуктов — 2–5 см.**

## Опыт работы

| Период | Организация | Должность |
|---|---|---|
| 11.2025 — настоящее время | Университет Иннополис | Руководитель направления |
| 01.2024 — 11.2025 | Университет Иннополис | Ведущий архитектор |
| 09.2005 — 12.2023 | ООО «Газпром добыча Ямбург» | Руководитель группы ГИС |

### Ключевые результаты

- **Корпоративная ГИС для 1000+ пользователей:** спроектировал и возглавил миграцию с ArcGIS Enterprise на отечественный технологический стек — «НАШа ГИС», Astra Linux и PostGIS — без остановки бизнес-процессов.
- **Единая ГИС предприятия:** участвовал в создании централизованной системы управления пространственными данными на ArcSDE / MS SQL Server.
- **ГИС и цифровая трансформация:** руководство разработкой и внедрением корпоративных и отраслевых геоинформационных решений.
- **Отраслевая экспертиза:** автор четырёх отраслевых статей; первое место в корпоративном конкурсе ПАО «Газпром» в номинации «Компьютерное проектирование и ИТ».
- **Научно-практическая деятельность:** доклад в 2026 году на XV международной конференции в рамках Татарстанского нефтегазохимического форума.

## Технологический стек

**Languages & Data:** Python 3.12, SQL, Pandas, GeoPandas  
**Geospatial:** GDAL 3.12, PDAL 2.9.3, LASpy, PostgreSQL 15, PostGIS  
**Geodesy & Photogrammetry:** RTKLIB, gLAB, OpenDroneMap, OpenSfM, OpenMVS  
**Machine Learning:** PyTorch, PyTorch Lightning, Myria3D, RandLA-Net, scikit-learn, TensorFlow  
**Backend & Infrastructure:** Celery, Redis, MinIO, Docker, Linux, CI/CD  
**GIS & Visualization:** ArcGIS Enterprise, GeoServer, QGIS, FME, MapLibre GL JS, OpenLayers, CityJSON

## Образование

- **Пермский национальный исследовательский политехнический университет**, 2003. Горный инженер-маркшейдер, специализация «Геоинформационные системы».
- **Корпоративный институт ПАО «Газпром»:** «Цифровая трансформация предприятия» (110 часов), «Планирование управления персоналом» (90 часов).

---

## English summary

**Geospatial AI & GIS Solutions Architect with 20 years of experience** in enterprise GIS architecture, geospatial data engineering, energy infrastructure and digital transformation.

I combine enterprise-scale GIS leadership with hands-on engineering of end-to-end geospatial processing and AI workflows. My work spans GNSS geodesy (RTK/PPK/PPP), UAV photogrammetry, LiDAR point-cloud processing, machine learning and production data platforms.

**Core expertise**
- Enterprise GIS architecture, PostGIS and large-scale spatial data platforms.
- LiDAR processing with PDAL: ground classification, DTM, HAG and geometric point-cloud features.
- UAV photogrammetry with OpenDroneMap, OpenSfM and OpenMVS.
- GNSS workflows using RTKLIB and gLAB (RTK/PPK/PPP).
- End-to-end point-cloud ML workflows: dataset preparation, feature engineering, model training, validation, inference and prediction post-processing with Myria3D, RandLA-Net and PyTorch.
- Production architecture with Python, Celery, Redis, Docker, PostgreSQL/PostGIS and MinIO.
- Technical leadership, R&D architecture and migration of enterprise GIS platforms.

**Selected domains:** power-line infrastructure inspection, oil & gas, urban digital twins, UAV and LiDAR data processing.

**Target roles:** Geospatial AI Architect · GIS Solutions Architect · Technical Lead · Senior Geospatial Engineer · LiDAR / Point Cloud ML Engineer.
