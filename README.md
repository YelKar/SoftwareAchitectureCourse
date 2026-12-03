# Lights, Please

## Описание

«Lights, Please» — модульная платформа домашней автоматизации для семей: свет, замки и камеры покупаются по одному устройству, настраиваются по QR без технических навыков и управляются из мобильного приложения. Критичные сценарии (отпереть дверь, включить свет) работают локально и без интернета, а облако нужно для удалённого доступа, синхронизации и обезличенной аналитики по согласию пользователя.


## Навигация

### Анализ требований

| Файл                                       | Содержание                                                                          |
|--------------------------------------------|-------------------------------------------------------------------------------------|
| [details/usecases.md](details/usecases.md) | Сценарии использования (UC-01…UC-10); основной сценарий: UC-06, свет без интернета  |
| [details/bce_view.md](details/bce_view.md) | BCE-матрица: границы, управляющие объекты и сущности для каждого Use Case           |

### Архитектурные решения (ADR)

| Файл                                                                 | Содержание                                                                  |
|----------------------------------------------------------------------|-----------------------------------------------------------------------------|
| [adr/0001-local-first-tiers.md](adr/0001-local-first-tiers.md)       | ADR-0001: local-first, два уровня устройств (smart-tier и light-tier)       |
| [adr/0002-mqtt-outbound-only.md](adr/0002-mqtt-outbound-only.md)     | ADR-0002: MQTT 5 поверх TLS 1.3, только исходящие соединения               |
| [adr/0003-device-identity-onboarding.md](adr/0003-device-identity-onboarding.md) | ADR-0003: идентичность устройств с завода, QR claim-код и BLE-онбординг |
| [adr/0004-rules-on-hub.md](adr/0004-rules-on-hub.md)                 | ADR-0004: декларативные правила, исполняемые на хабе                        |
| [adr/0005-video-webrtc-relay.md](adr/0005-video-webrtc-relay.md)     | ADR-0005: видео напрямую по LAN, удалённо через WebRTC с TURN-релеем        |

### Документы и диаграммы

| Файл                                                                   | Содержание                                                                               |
|------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| [diagrams/likec4/specification.c4](diagrams/likec4/specification.c4)   | Спецификация LikeC4: типы элементов и связей                                             |
| [diagrams/likec4/model.c4](diagrams/likec4/model.c4)                   | Модель системы: акторы, внешние системы, устройства, хаб, облако и связи между ними      |
| [diagrams/likec4/views.c4](diagrams/likec4/views.c4)                   | Представления: C4 L1 System Context, L2 Container, L3 Component (хаб), Deployment        |
| [diagrams/likec4/deployment.c4](diagrams/likec4/deployment.c4)         | C4 Deployment: дом пользователя, смартфон, облако                                        |
| [SoftwareArchitectureCourse.slidev.md](SoftwareArchitectureCourse.slidev.md) | Презентация (Slidev): драйверы, ASR, уровни устройств, основной сценарий, ADR, риски |

### Просмотр

```bash
# диаграммы C4 (LikeC4)
npx likec4 start diagrams/likec4

# презентация
slidev SoftwareArchitectureCourse.slidev.md
```

## Описание каты

### Lights, Please

A home electronics giant wants to build a system for home automation: turning lights on and off, locking and
unlocking doors, remote camera observation, and future unspecified behavior.
* Users: each system will be sold to consumers (small families), but the company expects to sell thousands of these
units in the first three years.
* Requirements:
   1. the system must be as turnkey as possible, but be sold in modular units (camera, lock, thermostat, etc) for
easy purchase
   2. the units must be accessible over the Internet (for remote monitoring and access), and it is assumed the user
will have an existing WiFi setup (router and connection) to tap into
   3. customers can program the system to control the various modules according to their own needs
   4. the electrical engineering for the units will be taken care of by other groups, and the software protocols for
controlling the modules is flexible, according to the needs/designs of your architecture. (They will handle
implementing the module side of the protocol, once you have specified it to them.)
* Additional Context:
   1. willing to invest a large sum to get this new line of business off the ground
   2. collects data from customers who opt in to gather broader statistics
   3. international company

## Драйверы, ограничения и ASR

* Драйверы:
   1. **G1. Модульность:** покупка от одного устройства (замок или камера работают без обязательного хаба)
   2. **G2. Расширяемость:** рост линейки устройств через описание типа, без переделки ядра
   3. **G3. Аналитика:** сбор телеметрии только при согласии и строго в обезличенном виде
* Ограничения среды:
   1. **C1. Сеть:** домашний Wi-Fi пользователя, входящий трафик закрыт (NAT)
   2. **C2. Аудитория:** обычные семьи без технических навыков, только Plug & Play
   3. **C3. Ресурсы:** устройства должны иметь небольшую стоимость, следовательно, ограниченную производительность
* Архитектурно значимые требования:
   1. **A1. Автономность:** не менее 72 часов без интернета, свет и замок работают локально
   2. **A2. Безопасность:** нет открытых портов в доме, криптоидентичность устройств
   3. **A3. Задержка:** в LAN не более 300 мс, удалённая команда не более 2 с
   4. **A4. Plug & Play:** настройка модуля не более чем в 5 шагов, без ввода IP и портов
   5. **A5. Расширяемость:** новый тип устройства добавляется через Capability Catalog, без правок кода хаба