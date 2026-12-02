# Inventario de clases UML — Sprint 4

Declaraciones extraídas de los archivos Java y TypeScript suministrados. No incluye métodos generados por Lombok ni tipos inferidos no explícitos (salvo inject/signal/computed reconocidos).

## AlertCommandService
`com.jouletracker.platform.alerts.application.commandservices`
```text
INTERFACE AlertCommandService
+ handle(command: EvaluateConsumptionAlertCommand) : List<Alert>
+ evaluateUserSensors(userId: Long) : List<Alert>
+ handle(command: CreateAlertCommand) : Result<List<Alert>, ApplicationError>
+ handle(command: MarkAlertAsReadCommand) : Result<Alert, ApplicationError>
```

## MonthlyGoalCommandService
`com.jouletracker.platform.alerts.application.commandservices`
```text
INTERFACE MonthlyGoalCommandService
+ handle(command: CreateMonthlyGoalCommand) : Result<MonthlyGoal, ApplicationError>
+ handle(command: UpdateMonthlyGoalCommand) : Result<MonthlyGoal, ApplicationError>
+ handle(command: DeleteMonthlyGoalCommand) : Result<Void, ApplicationError>
```

## AlertCommandServiceImpl
`com.jouletracker.platform.alerts.application.internal.commandservices`
```text
CLASS AlertCommandServiceImpl implements/extends AlertCommandService
- PREVENTIVE_THRESHOLD_RATIO : double
- CRITICAL_EXCESS_RATIO : double
- alertRepository : AlertRepository
- devicesContextFacade : DevicesContextFacade
- iamContextFacade : IamContextFacade
- eventPublisher : ApplicationEventPublisher
+ AlertCommandServiceImpl(alertRepository: AlertRepository, devicesContextFacade: DevicesContextFacade, iamContextFacade: IamContextFacade, eventPublisher: ApplicationEventPublisher)
+ handle(command: EvaluateConsumptionAlertCommand) : List<Alert>
+ evaluateUserSensors(userId: Long) : List<Alert>
+ handle(command: CreateAlertCommand) : Result<List<Alert>, ApplicationError>
+ handle(command: MarkAlertAsReadCommand) : Result<Alert, ApplicationError>
- evaluateSnapshot(snapshot: SensorThresholdSnapshot, measuredPowerKw: Double, fallbackDeviceName: String) : List<Alert>
- saveIfNotDuplicate(snapshot: SensorThresholdSnapshot, title: String, description: String, severity: AlertSeverity) : Optional<Alert>
- resolveDeviceName(snapshot: SensorThresholdSnapshot, fallbackDeviceName: String, sensorDisplayName: String) : String
```

## MonthlyGoalCommandServiceImpl
`com.jouletracker.platform.alerts.application.internal.commandservices`
```text
CLASS MonthlyGoalCommandServiceImpl implements/extends MonthlyGoalCommandService
- monthlyGoalRepository : MonthlyGoalRepository
+ MonthlyGoalCommandServiceImpl(monthlyGoalRepository: MonthlyGoalRepository)
+ handle(command: CreateMonthlyGoalCommand) : Result<MonthlyGoal, ApplicationError>
+ handle(command: UpdateMonthlyGoalCommand) : Result<MonthlyGoal, ApplicationError>
+ handle(command: DeleteMonthlyGoalCommand) : Result<Void, ApplicationError>
```

## AlertQueryServiceImpl
`com.jouletracker.platform.alerts.application.internal.queryservices`
```text
CLASS AlertQueryServiceImpl implements/extends AlertQueryService
- alertRepository : AlertRepository
- alertCommandService : AlertCommandService
+ AlertQueryServiceImpl(alertRepository: AlertRepository, alertCommandService: AlertCommandService)
+ handle(query: GetAlertsByUserIdQuery) : List<Alert>
+ handle(query: GetActiveAlertsByUserIdQuery) : List<Alert>
+ handle(query: GetAlertSummaryByUserIdQuery) : AlertSummary
```

## MonthlyGoalQueryServiceImpl
`com.jouletracker.platform.alerts.application.internal.queryservices`
```text
CLASS MonthlyGoalQueryServiceImpl implements/extends MonthlyGoalQueryService
- monthlyGoalRepository : MonthlyGoalRepository
- energyMeasurementRepository : EnergyMeasurementRepository
+ MonthlyGoalQueryServiceImpl(monthlyGoalRepository: MonthlyGoalRepository, energyMeasurementRepository: EnergyMeasurementRepository)
+ handle(query: GetMonthlyGoalsByUserIdQuery) : List<MonthlyGoalProgress>
+ handle(query: GetMonthlyGoalByIdQuery) : Optional<MonthlyGoalProgress>
+ handle(query: GetCurrentMonthlyGoalQuery) : Optional<MonthlyGoalProgress>
+ toProgress(goal: MonthlyGoal) : MonthlyGoalProgress
- round2(value: double) : double
```

## CriticalAlertNotificationService
`com.jouletracker.platform.alerts.application.internal.services`
```text
CLASS CriticalAlertNotificationService
- LOGGER : Logger
- iamContextFacade : IamContextFacade
- businessEnergyContextFacade : BusinessEnergyContextFacade
- emailService : EmailService
- preferencesService : NotificationPreferencesService
+ CriticalAlertNotificationService(iamContextFacade: IamContextFacade, businessEnergyContextFacade: BusinessEnergyContextFacade, emailService: EmailService, preferencesService: NotificationPreferencesService)
+ notifyCriticalAlert(alert: Alert, snapshot: SensorThresholdSnapshot) : void
- addRecipient(recipients: Map<EmailAddress, String>, email: String, recipientName: String) : void
```

## MonthlyConsumptionAlertService
`com.jouletracker.platform.alerts.application.internal.services`
```text
CLASS MonthlyConsumptionAlertService
- thresholdService : MonthlyConsumptionThresholdService
- alertRepository : AlertRepository
+ MonthlyConsumptionAlertService(thresholdService: MonthlyConsumptionThresholdService, alertRepository: AlertRepository)
+ evaluateMonthlyConsumption(userId: Long) : Optional<Alert>
```

## MonthlyConsumptionThresholdService
`com.jouletracker.platform.alerts.application.internal.services`
```text
CLASS MonthlyConsumptionThresholdService
- thresholdRepository : MonthlyConsumptionThresholdRepository
- energyContextFacade : EnergyContextFacade
+ MonthlyConsumptionThresholdService(thresholdRepository: MonthlyConsumptionThresholdRepository, energyContextFacade: EnergyContextFacade)
+ getThreshold(userId: Long) : Optional<MonthlyConsumptionThreshold>
+ updateThreshold(userId: Long, monthlyLimitKwh: BigDecimal) : MonthlyConsumptionThreshold
+ isThresholdReached(userId: Long, currentConsumptionKwh: BigDecimal) : boolean
+ calculateConsumptionPercentage(userId: Long, currentConsumptionKwh: BigDecimal) : Optional<BigDecimal>
+ getConsumptionStatus(userId: Long) : MonthlyConsumptionStatus
+ getConsumptionStatus(userId: Long, reference: LocalDateTime) : MonthlyConsumptionStatus
- validateUserId(userId: Long) : void
```

## NotificationPreferencesService
`com.jouletracker.platform.alerts.application.internal.services`
```text
CLASS NotificationPreferencesService
- preferencesRepository : NotificationPreferencesRepository
+ NotificationPreferencesService(preferencesRepository: NotificationPreferencesRepository)
+ getPreferences(userId: Long) : NotificationPreferences
+ updatePreferences(userId: Long, emailEnabled: boolean, whatsappEnabled: boolean) : NotificationPreferences
+ isEmailEnabled(userId: Long) : boolean
+ isWhatsappEnabled(userId: Long) : boolean
- validateUserId(userId: Long) : void
```

## Alert
`com.jouletracker.platform.alerts.domain.model.aggregates`
```text
CLASS Alert extends AbstractDomainAggregateRoot<Alert>
- id : Long
- userId : Long
- sensorId : Long
- deviceId : Long
- title : String
- description : String
- severity : AlertSeverity
- actionUrl : String
- read : boolean
- status : AlertStatus
- createdAt : LocalDateTime
+ Alert()
+ Alert(id: Long, userId: Long, sensorId: Long, deviceId: Long, title: String, description: String, severity: AlertSeverity, actionUrl: String, read: boolean, status: AlertStatus, createdAt: LocalDateTime)
+ markAsRead() : void
```

## MonthlyConsumptionThreshold
`com.jouletracker.platform.alerts.domain.model.aggregates`
```text
CLASS MonthlyConsumptionThreshold extends AbstractDomainAggregateRoot<MonthlyConsumptionThreshold>
- userId : Long
- monthlyLimitKwh : BigDecimal
+ MonthlyConsumptionThreshold(userId: Long, monthlyLimitKwh: BigDecimal)
+ updateMonthlyLimit(monthlyLimitKwh: BigDecimal) : void
+ isThresholdReached(currentConsumptionKwh: BigDecimal) : boolean
+ calculateConsumptionPercentage(currentConsumptionKwh: BigDecimal) : BigDecimal
- validateConsumption(currentConsumptionKwh: BigDecimal) : void
```

## MonthlyGoal
`com.jouletracker.platform.alerts.domain.model.aggregates`
```text
CLASS MonthlyGoal extends AbstractDomainAggregateRoot<MonthlyGoal>
- id : Long
- userId : Long
- targetKwh : Double
- year : Integer
- month : Integer
+ MonthlyGoal()
+ MonthlyGoal(id: Long, userId: Long, targetKwh: Double, year: Integer, month: Integer)
+ MonthlyGoal(command: CreateMonthlyGoalCommand)
+ updateGoal(targetKwh: Double, year: Integer, month: Integer) : void
```

## NotificationPreferences
`com.jouletracker.platform.alerts.domain.model.aggregates`
```text
CLASS NotificationPreferences extends AbstractDomainAggregateRoot<NotificationPreferences>
- userId : Long
- emailEnabled : boolean
- whatsappEnabled : boolean
+ NotificationPreferences(userId: Long, emailEnabled: boolean, whatsappEnabled: boolean)
+ NotificationPreferences(userId: Long)
+ updatePreferences(emailEnabled: boolean, whatsappEnabled: boolean) : void
+ enableEmail() : void
+ disableEmail() : void
+ enableWhatsapp() : void
+ disableWhatsapp() : void
+ hasEnabledChannels() : boolean
```

## MonthlyGoalProgress
`com.jouletracker.platform.alerts.domain.model.entities`
```text
RECORD MonthlyGoalProgress
- id : Long
- userId : Long
- targetKwh : Double
- year : Integer
- month : Integer
- currentKwh : Double
- progressPercentage : Double
- remainingKwh : Double
- exceeded : boolean
```

## AlertSeverity
`com.jouletracker.platform.alerts.domain.model.valueobjects`
```text
ENUM AlertSeverity
+ INFO : AlertSeverity
+ WARNING : AlertSeverity
+ CRITICAL : AlertSeverity
- code : String
~ AlertSeverity(code: String)
+ fromString(value: String) : AlertSeverity
```

## AlertStatus
`com.jouletracker.platform.alerts.domain.model.valueobjects`
```text
ENUM AlertStatus
+ ACTIVE : AlertStatus
+ READ : AlertStatus
- displayName : String
~ AlertStatus(displayName: String)
+ fromString(value: String) : AlertStatus
```

## AlertRepository
`com.jouletracker.platform.alerts.domain.repositories`
```text
INTERFACE AlertRepository
+ save(alert: Alert) : Alert
+ findById(id: Long) : Optional<Alert>
+ findAllByUserIdOrderByCreatedAtDesc(userId: Long) : List<Alert>
+ existsActiveByUserIdAndSensorIdAndTitle(userId: Long, sensorId: Long, title: String) : boolean
```

## MonthlyConsumptionThresholdRepository
`com.jouletracker.platform.alerts.domain.repositories`
```text
INTERFACE MonthlyConsumptionThresholdRepository
+ findByUserId(userId: Long) : Optional<MonthlyConsumptionThreshold>
+ save(threshold: MonthlyConsumptionThreshold) : MonthlyConsumptionThreshold
```

## MonthlyGoalRepository
`com.jouletracker.platform.alerts.domain.repositories`
```text
INTERFACE MonthlyGoalRepository
+ save(goal: MonthlyGoal) : MonthlyGoal
+ findById(id: Long) : Optional<MonthlyGoal>
+ findAllByUserId(userId: Long) : List<MonthlyGoal>
+ findByUserIdAndYearAndMonth(userId: Long, year: Integer, month: Integer) : Optional<MonthlyGoal>
+ existsByUserIdAndYearAndMonth(userId: Long, year: Integer, month: Integer) : boolean
+ deleteById(id: Long) : void
```

## NotificationPreferencesRepository
`com.jouletracker.platform.alerts.domain.repositories`
```text
INTERFACE NotificationPreferencesRepository
+ findByUserId(userId: Long) : Optional<NotificationPreferences>
+ save(preferences: NotificationPreferences) : NotificationPreferences
```

## MonthlyGoalRepositoryImpl
`com.jouletracker.platform.alerts.infrastructure.persistence.jpa.adapters`
```text
CLASS MonthlyGoalRepositoryImpl implements/extends MonthlyGoalRepository
- persistenceRepository : MonthlyGoalPersistenceRepository
- domainEventPublisher : DomainEventPublisher
+ MonthlyGoalRepositoryImpl(persistenceRepository: MonthlyGoalPersistenceRepository, domainEventPublisher: DomainEventPublisher)
+ save(goal: MonthlyGoal) : MonthlyGoal
+ findById(id: Long) : Optional<MonthlyGoal>
+ findAllByUserId(userId: Long) : List<MonthlyGoal>
+ findByUserIdAndYearAndMonth(userId: Long, year: Integer, month: Integer) : Optional<MonthlyGoal>
+ existsByUserIdAndYearAndMonth(userId: Long, year: Integer, month: Integer) : boolean
+ deleteById(id: Long) : void
```

## MonthlyGoalPersistenceEntity
`com.jouletracker.platform.alerts.infrastructure.persistence.jpa.entities`
```text
CLASS MonthlyGoalPersistenceEntity extends AuditableAbstractPersistenceEntity
- userId : Long
- targetKwh : Double
- goalYear : Integer
- goalMonth : Integer
+ MonthlyGoalPersistenceEntity()
```

## AlertsController
`com.jouletracker.platform.alerts.interfaces.rest`
```text
CLASS AlertsController
- alertCommandService : AlertCommandService
- alertQueryService : AlertQueryService
+ AlertsController(alertCommandService: AlertCommandService, alertQueryService: AlertQueryService)
+ getAlerts(userId: Long, activeOnly: Boolean, severity: String, acceptLanguage: String) : ResponseEntity<List<AlertResource>>
+ getActiveCriticalAlerts(userId: Long, acceptLanguage: String) : ResponseEntity<List<AlertResource>>
+ createAlert(resource: CreateAlertResource) : ResponseEntity<?>
+ markAlertAsRead(id: Long, acceptLanguage: String) : ResponseEntity<?>
+ updateAlertAsRead(id: Long, acceptLanguage: String) : ResponseEntity<?>
```

## MonthlyConsumptionThresholdController
`com.jouletracker.platform.alerts.interfaces.rest`
```text
CLASS MonthlyConsumptionThresholdController
- thresholdService : MonthlyConsumptionThresholdService
- iamContextFacade : IamContextFacade
+ MonthlyConsumptionThresholdController(thresholdService: MonthlyConsumptionThresholdService, iamContextFacade: IamContextFacade)
+ getThreshold() : ResponseEntity<MonthlyConsumptionThresholdResource>
+ updateThreshold(resource: UpdateMonthlyConsumptionThresholdResource) : ResponseEntity<MonthlyConsumptionThresholdResource>
+ getConsumptionStatus() : ResponseEntity<MonthlyConsumptionStatus>
- resolveAuthenticatedUserId() : Long
```

## MonthlyGoalsController
`com.jouletracker.platform.alerts.interfaces.rest`
```text
CLASS MonthlyGoalsController
- monthlyGoalCommandService : MonthlyGoalCommandService
- monthlyGoalQueryService : MonthlyGoalQueryService
+ MonthlyGoalsController(monthlyGoalCommandService: MonthlyGoalCommandService, monthlyGoalQueryService: MonthlyGoalQueryService)
+ createMonthlyGoal(resource: CreateMonthlyGoalResource, userId: Long) : ResponseEntity<?>
+ getMonthlyGoals(userId: Long) : ResponseEntity<List<MonthlyGoalResource>>
+ getCurrentMonthlyGoal(userId: Long, year: Integer, month: Integer) : ResponseEntity<MonthlyGoalResource>
+ getMonthlyGoalById(id: Long) : ResponseEntity<MonthlyGoalResource>
+ updateMonthlyGoal(id: Long, userId: Long, resource: UpdateMonthlyGoalResource) : ResponseEntity<?>
+ deleteMonthlyGoal(id: Long, userId: Long) : ResponseEntity<?>
```

## NotificationPreferencesController
`com.jouletracker.platform.alerts.interfaces.rest`
```text
CLASS NotificationPreferencesController
- preferencesService : NotificationPreferencesService
- iamContextFacade : IamContextFacade
+ NotificationPreferencesController(preferencesService: NotificationPreferencesService, iamContextFacade: IamContextFacade)
+ getPreferences() : ResponseEntity<NotificationPreferencesResource>
+ updatePreferences(resource: UpdateNotificationPreferencesResource) : ResponseEntity<NotificationPreferencesResource>
- resolveAuthenticatedUserId() : Long
```

## CancelSubscriptionUseCaseImpl
`com.jouletracker.platform.billing.application.internal`
```text
CLASS CancelSubscriptionUseCaseImpl implements/extends CancelSubscriptionUseCase
- LOGGER : Logger
- subscriptionRepository : SubscriptionRepository
+ CancelSubscriptionUseCaseImpl(subscriptionRepository: SubscriptionRepository)
+ handle(userId: Long) : Result<SubscriptionResult, ApplicationError>
```

## CancelSubscriptionUseCase
`com.jouletracker.platform.billing.application.usecases`
```text
INTERFACE CancelSubscriptionUseCase
+ handle(userId: Long) : Result<SubscriptionResult, ApplicationError>
```

## Subscription
`com.jouletracker.platform.billing.domain.model.aggregates`
```text
CLASS Subscription
- id : Long
- userId : Long
- plan : SubscriptionPlan
- status : SubscriptionStatus
- stripeCustomerId : String
- stripeCheckoutSessionId : String
- currentPeriodStart : Instant
- currentPeriodEnd : Instant
+ Subscription(id: Long, userId: Long, plan: SubscriptionPlan, status: SubscriptionStatus, stripeCustomerId: String, stripeCheckoutSessionId: String, currentPeriodStart: Instant, currentPeriodEnd: Instant)
+ createNone(userId: Long) : Subscription
+ createDefault(userId: Long) : Subscription
+ recordPendingCheckout(checkoutSessionId: String) : void
+ activatePlan(newPlan: SubscriptionPlan, checkoutSessionId: String, customerId: String, activatedAt: Instant) : void
+ cancel() : void
+ isActive() : boolean
+ isCanceled() : boolean
+ getId() : Long
+ assignId(id: Long) : void
+ getUserId() : Long
+ getPlan() : SubscriptionPlan
+ getStatus() : SubscriptionStatus
+ getStripeCustomerId() : String
+ getStripeCheckoutSessionId() : String
+ getCurrentPeriodStart() : Instant
+ getCurrentPeriodEnd() : Instant
```

## SubscriptionPlan
`com.jouletracker.platform.billing.domain.model.valueobjects`
```text
ENUM SubscriptionPlan
+ STARTER : SubscriptionPlan
+ PLUS : SubscriptionPlan
+ PRO : SubscriptionPlan
- displayName : String
- monthlyPriceCents : long
~ SubscriptionPlan(displayName: String, monthlyPriceCents: long)
+ getDisplayName() : String
+ getMonthlyPriceCents() : long
+ fromString(value: String) : SubscriptionPlan
```

## SubscriptionStatus
`com.jouletracker.platform.billing.domain.model.valueobjects`
```text
ENUM SubscriptionStatus
+ NONE : SubscriptionStatus
+ ACTIVE : SubscriptionStatus
+ PENDING_PAYMENT : SubscriptionStatus
+ CANCELED : SubscriptionStatus
```

## SubscriptionRepository
`com.jouletracker.platform.billing.domain.repositories`
```text
INTERFACE SubscriptionRepository
+ findByUserId(userId: Long) : Optional<Subscription>
+ findByStripeCheckoutSessionId(stripeCheckoutSessionId: String) : Optional<Subscription>
+ save(subscription: Subscription) : Subscription
```

## StripeCheckoutGateway
`com.jouletracker.platform.billing.domain.services`
```text
INTERFACE StripeCheckoutGateway
+ createCheckoutSession(userId: Long, userEmail: String, plan: SubscriptionPlan, successUrl: String, cancelUrl: String) : CheckoutSessionCreated
+ retrieveCheckoutSession(sessionId: String) : CheckoutSessionVerification
+ verifyWebhookSignature(payload: String, signatureHeader: String) : boolean
```

## SubscriptionRepositoryAdapter
`com.jouletracker.platform.billing.infrastructure.persistence.jpa.adapters`
```text
CLASS SubscriptionRepositoryAdapter implements/extends SubscriptionRepository
- jpaRepository : SpringDataJpaSubscriptionRepository
- mapper : SubscriptionPersistenceMapper
+ SubscriptionRepositoryAdapter(jpaRepository: SpringDataJpaSubscriptionRepository, mapper: SubscriptionPersistenceMapper)
+ findByUserId(userId: Long) : Optional<Subscription>
+ findByStripeCheckoutSessionId(stripeCheckoutSessionId: String) : Optional<Subscription>
+ save(subscription: Subscription) : Subscription
```

## SubscriptionsController
`com.jouletracker.platform.billing.interfaces.rest`
```text
CLASS SubscriptionsController
- getCurrentSubscriptionUseCase : GetCurrentSubscriptionUseCase
- createCheckoutSessionUseCase : CreateCheckoutSessionUseCase
- confirmCheckoutSessionUseCase : ConfirmCheckoutSessionUseCase
- cancelSubscriptionUseCase : CancelSubscriptionUseCase
- handleStripeWebhookUseCase : HandleStripeWebhookUseCase
+ SubscriptionsController(getCurrentSubscriptionUseCase: GetCurrentSubscriptionUseCase, createCheckoutSessionUseCase: CreateCheckoutSessionUseCase, confirmCheckoutSessionUseCase: ConfirmCheckoutSessionUseCase, cancelSubscriptionUseCase: CancelSubscriptionUseCase, handleStripeWebhookUseCase: HandleStripeWebhookUseCase)
+ getMySubscription(principal: AuthenticatedUserDetails) : ResponseEntity<?>
+ createCheckoutSession(request: CreateCheckoutSessionRequest, principal: AuthenticatedUserDetails) : ResponseEntity<?>
+ confirmCheckoutSession(request: ConfirmCheckoutSessionRequest, principal: AuthenticatedUserDetails) : ResponseEntity<?>
+ cancelMySubscription(principal: AuthenticatedUserDetails) : ResponseEntity<?>
+ handleWebhook(payload: String, stripeSignature: String) : ResponseEntity<?>
- resolveAuthenticatedUser(principal: AuthenticatedUserDetails) : AuthenticatedUserDetails
```

## BusinessAreaCommandServiceImpl
`com.jouletracker.platform.businessenergy.application.internal.commandservices`
```text
CLASS BusinessAreaCommandServiceImpl implements/extends BusinessAreaCommandService
- businessAreaRepository : BusinessAreaRepository
- eventPublisher : ApplicationEventPublisher
+ BusinessAreaCommandServiceImpl(businessAreaRepository: BusinessAreaRepository, eventPublisher: ApplicationEventPublisher)
+ BusinessAreaCommandServiceImpl(businessAreaRepository: BusinessAreaRepository)
+ handle(command: CreateBusinessAreaCommand) : Result<BusinessArea, ApplicationError>
+ handle(command: UpdateBusinessAreaCommand) : Result<BusinessArea, ApplicationError>
+ handle(command: DeleteBusinessAreaCommand) : Result<Void, ApplicationError>
- publishRecipientsConfiguredEventIfPresent(businessArea: BusinessArea) : void
```

## BusinessAreaQueryServiceImpl
`com.jouletracker.platform.businessenergy.application.internal.queryservices`
```text
CLASS BusinessAreaQueryServiceImpl implements/extends BusinessAreaQueryService
- DEFAULT_TARIFF_PEN_PER_KWH : double
- businessAreaRepository : BusinessAreaRepository
- devicesContextFacade : DevicesContextFacade
- energyMeasurementRepository : EnergyMeasurementRepository
+ BusinessAreaQueryServiceImpl(businessAreaRepository: BusinessAreaRepository, devicesContextFacade: DevicesContextFacade, energyMeasurementRepository: EnergyMeasurementRepository)
+ handle(query: GetAllBusinessAreasQuery) : List<BusinessArea>
+ handle(query: GetBusinessAreaByIdQuery) : Optional<BusinessArea>
+ handle(query: GetBusinessDashboardMetricsQuery) : BusinessDashboardMetrics
+ handle(query: GetBusinessAreaMetricsByIdQuery) : Optional<BusinessAreaMetrics>
- computeAreaMetrics(area: BusinessArea, userDevices: List<DeviceTelemetrySnapshot>, period: ConsumptionPeriod, periodStart: LocalDateTime, now: LocalDateTime) : BusinessAreaMetrics
- resolveDeviceKwh(userId: Long, device: DeviceTelemetrySnapshot, period: ConsumptionPeriod, periodStart: LocalDateTime, now: LocalDateTime) : double
- matchesArea(device: DeviceTelemetrySnapshot, area: BusinessArea) : boolean
- resolvePeriodStart(reference: LocalDateTime, period: ConsumptionPeriod) : LocalDateTime
- round2(value: double) : double
```

## BusinessArea
`com.jouletracker.platform.businessenergy.domain.model.aggregates`
```text
CLASS BusinessArea extends AbstractDomainAggregateRoot<BusinessArea>
- EMAIL_PATTERN : Pattern
- RECIPIENT_DELIMITER_PATTERN : Pattern
- id : Long
- userId : Long
- name : String
- floor : String
- description : String
- icon : String
- notificationRecipients : Set<String>
+ BusinessArea(id: Long, userId: Long, name: String, floor: String, description: String, icon: String)
+ BusinessArea(id: Long, userId: Long, name: String, description: String)
+ BusinessArea(command: CreateBusinessAreaCommand)
+ updateDetails(name: String, floor: String, description: String, icon: String) : void
+ addNotificationRecipient(email: String) : void
+ removeNotificationRecipient(email: String) : void
+ replaceNotificationRecipients(emails: List<String>) : void
+ getNotificationRecipients() : Set<String>
+ hasNotificationRecipients() : boolean
- normalizeEmail(email: String) : String
```

## BusinessAreaMetrics
`com.jouletracker.platform.businessenergy.domain.model.entities`
```text
RECORD BusinessAreaMetrics
- areaId : Long
- userId : Long
- name : String
- floor : String
- description : String
- icon : String
- deviceCount : int
- onlineDeviceCount : int
- currentPowerKw : double
- todayKwh : double
- todayCostSoles : double
- hasDevices : boolean
```

## BusinessDashboardMetrics
`com.jouletracker.platform.businessenergy.domain.model.entities`
```text
RECORD BusinessDashboardMetrics
- userId : Long
- period : String
- totalAreas : int
- totalPowerKw : double
- totalTodayKwh : double
- totalTodayCostSoles : double
- highestConsumptionAreaName : String
- areas : List<BusinessAreaMetrics>
```

## BusinessAreaRepository
`com.jouletracker.platform.businessenergy.domain.repositories`
```text
INTERFACE BusinessAreaRepository
+ findAllByUserId(userId: Long) : List<BusinessArea>
+ findById(id: Long) : Optional<BusinessArea>
+ save(businessArea: BusinessArea) : BusinessArea
+ existsByUserIdAndName(userId: Long, name: String) : boolean
+ deleteById(id: Long) : void
```

## BusinessEnergyContextFacade
`com.jouletracker.platform.businessenergy.interfaces.acl`
```text
CLASS BusinessEnergyContextFacade
- businessAreaRepository : BusinessAreaRepository
+ BusinessEnergyContextFacade(businessAreaRepository: BusinessAreaRepository)
+ existsBusinessAreaForUser(businessAreaId: Long, userId: Long) : boolean
+ fetchBusinessAreaNotificationSnapshot(businessAreaId: Long, userId: Long) : Optional<BusinessAreaNotificationSnapshot>
```

## BusinessAreasController
`com.jouletracker.platform.businessenergy.interfaces.rest`
```text
CLASS BusinessAreasController
- businessAreaCommandService : BusinessAreaCommandService
- businessAreaQueryService : BusinessAreaQueryService
+ BusinessAreasController(businessAreaCommandService: BusinessAreaCommandService, businessAreaQueryService: BusinessAreaQueryService)
+ createBusinessArea(resource: CreateBusinessAreaResource, userId: Long) : ResponseEntity<?>
+ getBusinessAreas(userId: Long) : ResponseEntity<List<BusinessAreaResource>>
+ getBusinessDashboardMetrics(userId: Long, period: String) : ResponseEntity<BusinessDashboardMetricsResource>
+ getBusinessAreaMetricsById(id: Long, period: String) : ResponseEntity<BusinessAreaMetricsResource>
+ getBusinessAreaById(id: Long) : ResponseEntity<BusinessAreaResource>
+ updateBusinessArea(id: Long, userId: Long, resource: UpdateBusinessAreaResource) : ResponseEntity<?>
+ deleteBusinessArea(id: Long, userId: Long) : ResponseEntity<?>
- resolveAuthenticatedUserId(requestedUserId: Long) : Long
```

## DeviceCommandService
`com.jouletracker.platform.devices.application.commandservices`
```text
INTERFACE DeviceCommandService
+ handle(command: CreateDeviceCommand) : Result<Device, ApplicationError>
+ handle(command: UpdateDeviceCommand) : Result<Device, ApplicationError>
+ handle(command: DeleteDeviceCommand) : Result<Void, ApplicationError>
```

## SensorCommandService
`com.jouletracker.platform.devices.application.commandservices`
```text
INTERFACE SensorCommandService
+ handle(command: RegisterSensorCommand) : Result<Sensor, ApplicationError>
+ handle(command: UpdateSensorCommand) : Result<Sensor, ApplicationError>
+ handle(command: DeleteSensorCommand) : Result<Void, ApplicationError>
```

## DeviceCommandServiceImpl
`com.jouletracker.platform.devices.application.internal.commandservices`
```text
CLASS DeviceCommandServiceImpl implements/extends DeviceCommandService
- deviceRepository : DeviceRepository
- eventPublisher : ApplicationEventPublisher
+ DeviceCommandServiceImpl(deviceRepository: DeviceRepository, eventPublisher: ApplicationEventPublisher)
+ handle(command: CreateDeviceCommand) : Result<Device, ApplicationError>
+ handle(command: UpdateDeviceCommand) : Result<Device, ApplicationError>
+ handle(command: DeleteDeviceCommand) : Result<Void, ApplicationError>
```

## SensorCommandServiceImpl
`com.jouletracker.platform.devices.application.internal.commandservices`
```text
CLASS SensorCommandServiceImpl implements/extends SensorCommandService
- sensorRepository : SensorRepository
- deviceRepository : DeviceRepository
- applianceProfileRepository : ApplianceProfileRepository
- businessAreaRepository : BusinessAreaRepository
+ SensorCommandServiceImpl(sensorRepository: SensorRepository, deviceRepository: DeviceRepository, applianceProfileRepository: ApplianceProfileRepository, businessAreaRepository: BusinessAreaRepository)
+ handle(command: RegisterSensorCommand) : Result<Sensor, ApplicationError>
+ handle(command: UpdateSensorCommand) : Result<Sensor, ApplicationError>
+ handle(command: DeleteSensorCommand) : Result<Void, ApplicationError>
- validateBusinessArea(businessAreaId: Long, userId: Long) : ApplicationError
```

## Device
`com.jouletracker.platform.devices.domain.model.aggregates`
```text
CLASS Device extends AbstractDomainAggregateRoot<Device>
- id : Long
- userId : Long
- name : String
- location : String
- category : String
- status : DeviceStatus
- currentPowerKw : Double
- powerLimitKw : Double
- maintenanceDueDate : String
- todayKwh : Double
- lastActivity : String
+ Device()
+ Device(id: Long, userId: Long, name: String, location: String, category: String, status: DeviceStatus, currentPowerKw: Double, powerLimitKw: Double, maintenanceDueDate: String, todayKwh: Double, lastActivity: String)
+ Device(command: CreateDeviceCommand)
+ updateDetails(name: String, location: String, category: String, status: DeviceStatus, powerLimitKw: Double, maintenanceDueDate: String) : void
+ updateTelemetry(powerKw: Double, todayKwh: Double, lastActivity: String) : void
+ onDeleted() : void
```

## Sensor
`com.jouletracker.platform.devices.domain.model.aggregates`
```text
CLASS Sensor extends AbstractDomainAggregateRoot<Sensor>
- id : Long
- userId : Long
- businessAreaId : Long
- name : String
- model : String
- serialNumber : SerialNumber
- status : SensorNetworkStatus
- currentPowerKw : Double
- todayKwh : Double
- assignedDeviceId : Long
- assignedDeviceName : String
- assignedDeviceCategory : String
- applianceProfileId : Long
- applianceProfileName : String
- recommendedDailyKwh : Double
- lastSync : String
+ Sensor()
+ Sensor(id: Long, userId: Long, name: String, model: String, serialNumber: SerialNumber, status: SensorNetworkStatus, currentPowerKw: Double, todayKwh: Double, assignedDeviceId: Long, assignedDeviceName: String, assignedDeviceCategory: String, applianceProfileId: Long, applianceProfileName: String, recommendedDailyKwh: Double, lastSync: String)
+ Sensor(command: RegisterSensorCommand)
+ updateConfiguration(name: String, model: String, status: SensorNetworkStatus) : void
+ assignBusinessArea(businessAreaId: Long) : void
+ unassignBusinessArea() : void
+ assignDevice(deviceId: Long, deviceName: String, deviceCategory: String) : void
+ unassignDevice() : void
+ assignApplianceProfile(profileId: Long, profileName: String, recommendedDailyKwh: Double) : void
+ unassignApplianceProfile() : void
+ recordTelemetry(powerKw: Double, addedKwh: Double, timestamp: String) : void
+ onRegistered() : void
```

## ApplianceProfile
`com.jouletracker.platform.devices.domain.model.entities`
```text
CLASS ApplianceProfile
- id : Long
- name : String
- recommendedDailyKwh : Double
- typicalPowerWatts : String
- icon : String
+ ApplianceProfile(id: Long, name: String, recommendedDailyKwh: Double, typicalPowerWatts: String, icon: String)
+ ApplianceProfile(name: String, recommendedDailyKwh: Double, typicalPowerWatts: String, icon: String)
```

## DeviceStatus
`com.jouletracker.platform.devices.domain.model.valueobjects`
```text
ENUM DeviceStatus
+ ONLINE : DeviceStatus
+ STANDBY : DeviceStatus
+ OFF : DeviceStatus
- label : String
~ DeviceStatus(label: String)
+ getLabel() : String
+ getDisplayName() : String
+ fromDisplayName(text: String) : DeviceStatus
+ fromString(text: String) : DeviceStatus
```

## SensorNetworkStatus
`com.jouletracker.platform.devices.domain.model.valueobjects`
```text
ENUM SensorNetworkStatus
+ ONLINE : SensorNetworkStatus
+ OFFLINE : SensorNetworkStatus
- label : String
~ SensorNetworkStatus(label: String)
+ getLabel() : String
+ getDisplayName() : String
+ fromDisplayName(text: String) : SensorNetworkStatus
+ fromString(text: String) : SensorNetworkStatus
```

## SerialNumber
`com.jouletracker.platform.devices.domain.model.valueobjects`
```text
RECORD SerialNumber
- value : String
+ SerialNumber(value: String)
```

## ApplianceProfileRepository
`com.jouletracker.platform.devices.domain.repositories`
```text
INTERFACE ApplianceProfileRepository
+ findById(id: Long) : Optional<ApplianceProfile>
+ findByName(name: String) : Optional<ApplianceProfile>
+ findAll() : List<ApplianceProfile>
+ save(profile: ApplianceProfile) : ApplianceProfile
+ count() : long
```

## DeviceRepository
`com.jouletracker.platform.devices.domain.repositories`
```text
INTERFACE DeviceRepository
+ findById(id: Long) : Optional<Device>
+ findAllByUserId(userId: Long) : List<Device>
+ findAll() : List<Device>
+ save(device: Device) : Device
+ deleteById(id: Long) : void
+ existsByUserIdAndName(userId: Long, name: String) : boolean
```

## SensorRepository
`com.jouletracker.platform.devices.domain.repositories`
```text
INTERFACE SensorRepository
+ findById(id: Long) : Optional<Sensor>
+ findBySerialNumber(serialNumber: SerialNumber) : Optional<Sensor>
+ findAllByUserId(userId: Long) : List<Sensor>
+ findAll() : List<Sensor>
+ findByAssignedDeviceId(deviceId: Long) : List<Sensor>
+ save(sensor: Sensor) : Sensor
+ deleteById(id: Long) : void
+ existsBySerialNumber(serialNumber: SerialNumber) : boolean
```

## DevicesController
`com.jouletracker.platform.devices.interfaces.rest`
```text
CLASS DevicesController
- deviceCommandService : DeviceCommandService
- deviceQueryService : DeviceQueryService
+ DevicesController(deviceCommandService: DeviceCommandService, deviceQueryService: DeviceQueryService)
+ createDevice(resource: CreateDeviceResource, userId: Long) : ResponseEntity<?>
+ getDevices(userId: Long) : ResponseEntity<List<DeviceResource>>
+ getDeviceById(id: Long) : ResponseEntity<DeviceResource>
+ updateDevice(id: Long, userId: Long, resource: UpdateDeviceResource) : ResponseEntity<?>
+ deleteDevice(id: Long, userId: Long) : ResponseEntity<?>
```

## SensorsController
`com.jouletracker.platform.devices.interfaces.rest`
```text
CLASS SensorsController
- sensorCommandService : SensorCommandService
- sensorQueryService : SensorQueryService
+ SensorsController(sensorCommandService: SensorCommandService, sensorQueryService: SensorQueryService)
+ registerSensor(resource: RegisterSensorResource, userId: Long) : ResponseEntity<?>
+ getSensors(userId: Long) : ResponseEntity<List<SensorResource>>
+ getSensorById(id: Long) : ResponseEntity<SensorResource>
+ updateSensor(id: Long, userId: Long, resource: UpdateSensorResource) : ResponseEntity<?>
+ deleteSensor(id: Long, userId: Long) : ResponseEntity<?>
```

## EnergyMeasurementCommandServiceImpl
`com.jouletracker.platform.energy.application.internal.commandservices`
```text
CLASS EnergyMeasurementCommandServiceImpl implements/extends EnergyMeasurementCommandService
- measurementRepository : EnergyMeasurementRepository
- devicesContextFacade : DevicesContextFacade
- alertCommandService : AlertCommandService
+ EnergyMeasurementCommandServiceImpl(measurementRepository: EnergyMeasurementRepository, devicesContextFacade: DevicesContextFacade, alertCommandService: AlertCommandService)
+ handle(command: RegisterEnergyMeasurementCommand) : Result<EnergyMeasurement, ApplicationError>
```

## ConsumptionHistoryQueryServiceImpl
`com.jouletracker.platform.energy.application.internal.queryservices`
```text
CLASS ConsumptionHistoryQueryServiceImpl implements/extends ConsumptionHistoryQueryService
- measurementRepository : EnergyMeasurementRepository
+ ConsumptionHistoryQueryServiceImpl(measurementRepository: EnergyMeasurementRepository)
+ handle(query: GetConsumptionHistoryQuery) : List<ConsumptionHistory>
- classifyStatus(powerKw: Double) : String
```

## EnergyMeasurement
`com.jouletracker.platform.energy.domain.model.aggregates`
```text
CLASS EnergyMeasurement extends AbstractDomainAggregateRoot<EnergyMeasurement>
- DEFAULT_TARIFF_PEN_PER_KWH : double
- CO2_KG_PER_KWH : double
- id : Long
- userId : Long
- sensorId : Long
- deviceId : Long
- deviceName : String
- deviceCategory : String
- powerKw : Double
- energyKwh : Double
- voltage : Double
- currentAmps : Double
- cost : Double
- measuredAt : LocalDateTime
+ EnergyMeasurement()
+ EnergyMeasurement(id: Long, userId: Long, sensorId: Long, deviceId: Long, deviceName: String, deviceCategory: String, powerKw: Double, energyKwh: Double, voltage: Double, currentAmps: Double, cost: Double, measuredAt: LocalDateTime)
+ EnergyMeasurement(command: RegisterEnergyMeasurementCommand)
+ markAsRegistered() : void
+ calculateCost(kwh: double) : double
+ calculateAvoidedEmissionsKg(kwhSaved: double) : double
- calculateCurrentAmps(powerKw: double, voltage: double) : double
```

## ConsumptionHistory
`com.jouletracker.platform.energy.domain.model.entities`
```text
RECORD ConsumptionHistory
- id : Long
- deviceId : Long
- deviceName : String
- category : String
- powerKw : Double
- energyKwh : Double
- cost : Double
- status : String
- recordedAt : LocalDateTime
```

## ConsumptionSummary
`com.jouletracker.platform.energy.domain.model.entities`
```text
RECORD ConsumptionSummary
- userId : Long
- period : ConsumptionPeriod
- totalKwh : Double
- totalCost : Double
- averagePowerKw : Double
- peakPowerKw : Double
- variationPercentage : Double
- avoidedEmissionsKg : Double
- activeDevicesCount : Integer
```

## EnergyReading
`com.jouletracker.platform.energy.domain.model.entities`
```text
RECORD EnergyReading
- id : Long
- label : String
- timestamp : LocalDateTime
- kwh : Double
- powerKw : Double
- cost : Double
- deviceId : Long
- deviceName : String
```

## ConsumptionPeriod
`com.jouletracker.platform.energy.domain.model.valueobjects`
```text
ENUM ConsumptionPeriod
+ DAILY : ConsumptionPeriod
+ WEEKLY : ConsumptionPeriod
+ MONTHLY : ConsumptionPeriod
+ YEARLY : ConsumptionPeriod
- code : String
- displayName : String
~ ConsumptionPeriod(code: String, displayName: String)
+ fromString(value: String) : ConsumptionPeriod
```

## EnergyMeasurementRepository
`com.jouletracker.platform.energy.domain.repositories`
```text
INTERFACE EnergyMeasurementRepository
+ save(measurement: EnergyMeasurement) : EnergyMeasurement
+ findById(id: Long) : Optional<EnergyMeasurement>
+ findAllByUserId(userId: Long) : List<EnergyMeasurement>
+ findAllByUserIdAndMeasuredAtBetween(userId: Long, start: LocalDateTime, end: LocalDateTime) : List<EnergyMeasurement>
+ findAllByUserIdAndDeviceIdAndMeasuredAtBetween(userId: Long, deviceId: Long, start: LocalDateTime, end: LocalDateTime) : List<EnergyMeasurement>
+ findTopBySensorIdOrderByMeasuredAtDesc(sensorId: Long) : Optional<EnergyMeasurement>
```

## TelemetryController
`com.jouletracker.platform.energy.interfaces.rest`
```text
CLASS TelemetryController
- energyMeasurementCommandService : EnergyMeasurementCommandService
- energyReadingQueryService : EnergyReadingQueryService
+ TelemetryController(energyMeasurementCommandService: EnergyMeasurementCommandService, energyReadingQueryService: EnergyReadingQueryService)
+ receiveEnergyReading(resource: RegisterTelemetryReadingResource, userId: Long) : ResponseEntity<?>
+ getLatestSensorReading(id: Long) : ResponseEntity<?>
```

## ForgotPasswordUseCase
`com.jouletracker.platform.iam.application.usecases`
```text
INTERFACE ForgotPasswordUseCase
+ handle(command: ForgotPasswordCommand) : Result<String, ApplicationError>
```

## ResetPasswordUseCase
`com.jouletracker.platform.iam.application.usecases`
```text
INTERFACE ResetPasswordUseCase
+ handle(command: ResetPasswordCommand) : Result<String, ApplicationError>
```

## SignInUseCase
`com.jouletracker.platform.iam.application.usecases`
```text
INTERFACE SignInUseCase
+ handle(command: SignInCommand) : Result<AuthenticatedUserResult, ApplicationError>
```

## SignUpUseCase
`com.jouletracker.platform.iam.application.usecases`
```text
INTERFACE SignUpUseCase
+ handle(command: SignUpCommand) : Result<UserResult, ApplicationError>
```

## VerifyEmailUseCase
`com.jouletracker.platform.iam.application.usecases`
```text
INTERFACE VerifyEmailUseCase
+ handle(command: VerifyEmailCommand) : Result<UserResult, ApplicationError>
```

## User
`com.jouletracker.platform.iam.domain.model.aggregates`
```text
CLASS User extends AbstractDomainAggregateRoot<User>
- id : UserId
- email : EmailAddress
- passwordHash : PasswordHash
- firstName : String
- lastName : String
- phone : String
- status : UserStatus
- emailVerified : boolean
- deactivatedAt : Instant
- roles : Set<Role>
+ User(id: UserId, email: EmailAddress, passwordHash: PasswordHash, firstName: String, lastName: String, phone: String, status: UserStatus, emailVerified: boolean, deactivatedAt: Instant, roles: Set<Role>)
+ User(id: UserId, email: EmailAddress, passwordHash: PasswordHash, firstName: String, lastName: String, status: UserStatus, emailVerified: boolean, deactivatedAt: Instant, roles: Set<Role>)
+ User(id: UserId, email: EmailAddress, passwordHash: PasswordHash, firstName: String, lastName: String, status: UserStatus, emailVerified: boolean, roles: Set<Role>)
+ User(id: UserId, email: EmailAddress, passwordHash: PasswordHash, firstName: String, lastName: String, roles: Set<Role>, emailVerified: boolean)
+ create(email: EmailAddress, passwordHash: PasswordHash, firstName: String, lastName: String, roles: Set<Role>) : User
+ confirmEmail() : void
+ assignId(id: UserId) : void
+ updateProfile(firstName: String, lastName: String, phone: String) : void
+ updatePassword(newPasswordHash: PasswordHash) : void
+ deactivate(deactivatedAt: Instant) : void
+ updateStatus(newStatus: UserStatus, timestamp: Instant) : void
+ canAuthenticate() : boolean
+ isDeactivated() : boolean
+ isRestricted() : boolean
+ isAdmin() : boolean
+ getFullName() : String
- validateName(name: String, fieldName: String) : String
- normalizePhone(phone: String) : String
- normalizeOptionalName(name: String) : String
+ getId() : UserId
+ getEmail() : EmailAddress
+ getPasswordHash() : PasswordHash
+ getFirstName() : String
+ getLastName() : String
+ getPhone() : String
+ getStatus() : UserStatus
+ getRoles() : Set<Role>
+ isEmailVerified() : boolean
+ getDeactivatedAt() : Instant
```

## EmailVerificationToken
`com.jouletracker.platform.iam.domain.model.entities`
```text
CLASS EmailVerificationToken
- id : Long
- token : String
- userId : UserId
- expiresAt : Instant
- usedAt : Instant
+ EmailVerificationToken(id: Long, token: String, userId: UserId, expiresAt: Instant, usedAt: Instant)
+ create(userId: UserId, token: String, validityDuration: Duration) : EmailVerificationToken
+ isExpired() : boolean
+ isUsed() : boolean
+ isValid() : boolean
+ markAsUsed() : void
+ getStatus() : VerificationTokenStatus
+ getId() : Long
+ assignId(id: Long) : void
+ getToken() : String
+ getUserId() : UserId
+ getExpiresAt() : Instant
+ getUsedAt() : Instant
```

## PasswordResetToken
`com.jouletracker.platform.iam.domain.model.entities`
```text
CLASS PasswordResetToken
- id : Long
- token : String
- userId : UserId
- expiresAt : Instant
- usedAt : Instant
+ PasswordResetToken(id: Long, token: String, userId: UserId, expiresAt: Instant, usedAt: Instant)
+ create(userId: UserId, token: String, validityDuration: Duration) : PasswordResetToken
+ isExpired() : boolean
+ isUsed() : boolean
+ isValid() : boolean
+ markAsUsed() : void
+ getStatus() : PasswordResetTokenStatus
+ getId() : Long
+ assignId(id: Long) : void
+ getToken() : String
+ getUserId() : UserId
+ getExpiresAt() : Instant
+ getUsedAt() : Instant
```

## EmailAddress
`com.jouletracker.platform.iam.domain.model.valueobjects`
```text
RECORD EmailAddress
- value : String
- EMAIL_PATTERN : Pattern
+ EmailAddress(value: String)
+ of(value: String) : EmailAddress
```

## PasswordHash
`com.jouletracker.platform.iam.domain.model.valueobjects`
```text
RECORD PasswordHash
- value : String
+ PasswordHash(value: String)
+ of(value: String) : PasswordHash
```

## PasswordResetTokenStatus
`com.jouletracker.platform.iam.domain.model.valueobjects`
```text
ENUM PasswordResetTokenStatus
+ PENDING : PasswordResetTokenStatus
+ USED : PasswordResetTokenStatus
+ EXPIRED : PasswordResetTokenStatus
```

## Role
`com.jouletracker.platform.iam.domain.model.valueobjects`
```text
ENUM Role
+ ROLE_USER : Role
+ ROLE_BUSINESS : Role
+ ROLE_ADMIN : Role
+ toDbName() : String
+ fromDbName(dbName: String) : Role
```

## UserStatus
`com.jouletracker.platform.iam.domain.model.valueobjects`
```text
ENUM UserStatus
+ PENDING_VERIFICATION : UserStatus
+ ACTIVE : UserStatus
+ SUSPENDED : UserStatus
+ BANNED : UserStatus
+ INACTIVE : UserStatus
```

## VerificationTokenStatus
`com.jouletracker.platform.iam.domain.model.valueobjects`
```text
ENUM VerificationTokenStatus
+ PENDING : VerificationTokenStatus
+ USED : VerificationTokenStatus
+ EXPIRED : VerificationTokenStatus
```

## EmailVerificationTokenRepository
`com.jouletracker.platform.iam.domain.repositories`
```text
INTERFACE EmailVerificationTokenRepository
+ findByToken(token: String) : Optional<EmailVerificationToken>
+ save(token: EmailVerificationToken) : EmailVerificationToken
+ deleteByUserId(userId: UserId) : void
```

## PasswordResetTokenRepository
`com.jouletracker.platform.iam.domain.repositories`
```text
INTERFACE PasswordResetTokenRepository
+ findByToken(token: String) : Optional<PasswordResetToken>
+ save(token: PasswordResetToken) : PasswordResetToken
+ deleteByUserId(userId: UserId) : void
```

## UserRepository
`com.jouletracker.platform.iam.domain.repositories`
```text
INTERFACE UserRepository
+ findById(id: UserId) : Optional<User>
+ findAll() : List<User>
+ findByEmail(email: EmailAddress) : Optional<User>
+ existsByEmail(email: EmailAddress) : boolean
+ save(user: User) : User
```

## EmailService
`com.jouletracker.platform.iam.domain.services`
```text
INTERFACE EmailService
+ sendVerificationEmail(recipient: EmailAddress, recipientName: String, verificationToken: String) : void
+ sendPasswordResetEmail(recipient: EmailAddress, recipientName: String, resetToken: String) : void
+ sendPasswordResetEmail(recipient: EmailAddress, recipientName: String, resetToken: String, locale: Locale) : void
+ sendCriticalAlertEmail(recipient: EmailAddress, recipientName: String, alertTitle: String, alertDescription: String, sensorName: String, businessAreaName: String) : void
```

## AuthenticationController
`com.jouletracker.platform.iam.interfaces.rest`
```text
CLASS AuthenticationController
- signUpUseCase : SignUpUseCase
- signInUseCase : SignInUseCase
- verifyEmailUseCase : VerifyEmailUseCase
- resendVerificationUseCase : ResendVerificationUseCase
- forgotPasswordUseCase : ForgotPasswordUseCase
- resetPasswordUseCase : ResetPasswordUseCase
+ AuthenticationController(signUpUseCase: SignUpUseCase, signInUseCase: SignInUseCase, verifyEmailUseCase: VerifyEmailUseCase, resendVerificationUseCase: ResendVerificationUseCase, forgotPasswordUseCase: ForgotPasswordUseCase, resetPasswordUseCase: ResetPasswordUseCase)
+ signUp(request: SignUpRequest) : ResponseEntity<?>
+ signIn(request: SignInRequest) : ResponseEntity<?>
+ verifyEmail(token: String) : ResponseEntity<?>
+ resendVerification(request: ResendVerificationRequest) : ResponseEntity<?>
+ forgotPassword(request: ForgotPasswordRequest) : ResponseEntity<?>
+ resetPassword(request: ResetPasswordRequest) : ResponseEntity<?>
```

## HomeConfigurationService
`com.jouletracker.platform.monitoringspace.application.internal.services`
```text
CLASS HomeConfigurationService
- homeRepository : HomeConfigurationRepository
+ HomeConfigurationService(homeRepository: HomeConfigurationRepository)
+ getConfiguration(userId: Long) : Optional<HomeConfiguration>
+ updateConfiguration(userId: Long, homeType: String, occupants: Integer, location: String, tariff: String) : HomeConfiguration
- validateUserId(userId: Long) : void
```

## HomeConfiguration
`com.jouletracker.platform.monitoringspace.domain.model.aggregates`
```text
CLASS HomeConfiguration extends AbstractDomainAggregateRoot<HomeConfiguration>
- VALID_HOME_TYPES : Set<String>
- userId : Long
- homeType : String
- occupants : Integer
- location : String
- tariff : String
+ HomeConfiguration(userId: Long)
+ HomeConfiguration(userId: Long, homeType: String, occupants: Integer, location: String, tariff: String)
+ updateConfiguration(homeType: String, occupants: Integer, location: String, tariff: String) : void
```

## HomeConfigurationRepository
`com.jouletracker.platform.monitoringspace.domain.repositories`
```text
INTERFACE HomeConfigurationRepository
+ findByUserId(userId: Long) : Optional<HomeConfiguration>
+ save(configuration: HomeConfiguration) : HomeConfiguration
```

## HomeConfigurationRepositoryImpl
`com.jouletracker.platform.monitoringspace.infrastructure.persistence.jpa.adapters`
```text
CLASS HomeConfigurationRepositoryImpl implements/extends HomeConfigurationRepository
- persistenceRepository : HomeConfigurationPersistenceRepository
+ HomeConfigurationRepositoryImpl(persistenceRepository: HomeConfigurationPersistenceRepository)
+ findByUserId(userId: Long) : Optional<HomeConfiguration>
+ save(configuration: HomeConfiguration) : HomeConfiguration
```

## HomeConfigurationPersistenceEntity
`com.jouletracker.platform.monitoringspace.infrastructure.persistence.jpa.entities`
```text
CLASS HomeConfigurationPersistenceEntity
- userId : Long
- homeType : String
- occupants : Integer
- location : String
- tariff : String
+ HomeConfigurationPersistenceEntity()
```

## HomeConfigurationController
`com.jouletracker.platform.monitoringspace.interfaces.rest`
```text
CLASS HomeConfigurationController
- homeService : HomeConfigurationService
- iamContextFacade : IamContextFacade
+ HomeConfigurationController(homeService: HomeConfigurationService, iamContextFacade: IamContextFacade)
+ getHomeConfiguration() : ResponseEntity<HomeConfigurationResource>
+ updateHomeConfiguration(resource: UpdateHomeConfigurationResource) : ResponseEntity<HomeConfigurationResource>
- resolveAuthenticatedUserId() : Long
- isHomeowner() : boolean
```

## RecommendationCommandServiceImpl
`com.jouletracker.platform.recommendations.application.internal.commandservices`
```text
CLASS RecommendationCommandServiceImpl implements/extends RecommendationCommandService
- recommendationRepository : RecommendationRepository
+ RecommendationCommandServiceImpl(recommendationRepository: RecommendationRepository)
+ handle(command: CreateRecommendationCommand) : Result<Recommendation, ApplicationError>
```

## RecommendationQueryServiceImpl
`com.jouletracker.platform.recommendations.application.internal.queryservices`
```text
CLASS RecommendationQueryServiceImpl implements/extends RecommendationQueryService
- recommendationRepository : RecommendationRepository
- dynamicRecommendationGeneratorService : DynamicRecommendationGeneratorService
+ RecommendationQueryServiceImpl(recommendationRepository: RecommendationRepository, dynamicRecommendationGeneratorService: DynamicRecommendationGeneratorService)
+ RecommendationQueryServiceImpl(recommendationRepository: RecommendationRepository)
+ handle(query: GetRecommendationsByUserIdQuery) : List<Recommendation>
```

## Recommendation
`com.jouletracker.platform.recommendations.domain.model.aggregates`
```text
CLASS Recommendation extends AbstractDomainAggregateRoot<Recommendation>
- id : Long
- userId : Long
- title : String
- description : String
- estimatedSavingKwh : Double
- estimatedSavingAmount : Double
- category : String
- completed : boolean
- createdAt : LocalDateTime
+ Recommendation()
+ Recommendation(command: CreateRecommendationCommand)
+ Recommendation(id: Long, userId: Long, title: String, description: String, estimatedSavingKwh: Double, estimatedSavingAmount: Double, category: String, completed: boolean, createdAt: LocalDateTime)
+ markAsCreated() : void
```

## RecommendationCategory
`com.jouletracker.platform.recommendations.domain.model.valueobjects`
```text
ENUM RecommendationCategory
+ SAVING : RecommendationCategory
+ EFFICIENCY : RecommendationCategory
+ MAINTENANCE : RecommendationCategory
+ GENERAL : RecommendationCategory
```

## RecommendationRepository
`com.jouletracker.platform.recommendations.domain.repositories`
```text
INTERFACE RecommendationRepository
+ save(recommendation: Recommendation) : Recommendation
+ findById(id: Long) : Optional<Recommendation>
+ findAllByUserId(userId: Long) : List<Recommendation>
```

## RecommendationRepositoryImpl
`com.jouletracker.platform.recommendations.infrastructure.persistence.jpa.adapters`
```text
CLASS RecommendationRepositoryImpl implements/extends RecommendationRepository
- persistenceRepository : RecommendationPersistenceRepository
+ RecommendationRepositoryImpl(persistenceRepository: RecommendationPersistenceRepository)
+ save(recommendation: Recommendation) : Recommendation
+ findById(id: Long) : Optional<Recommendation>
+ findAllByUserId(userId: Long) : List<Recommendation>
```

## RecommendationPersistenceEntity
`com.jouletracker.platform.recommendations.infrastructure.persistence.jpa.entities`
```text
CLASS RecommendationPersistenceEntity
- id : Long
- userId : Long
- title : String
- description : String
- estimatedSavingKwh : Double
- estimatedSavingAmount : Double
- category : String
- completed : boolean
- createdAt : LocalDateTime
+ getId() : Long
+ setId(id: Long) : void
```

## RecommendationsController
`com.jouletracker.platform.recommendations.interfaces.rest`
```text
CLASS RecommendationsController
- commandService : RecommendationCommandService
- queryService : RecommendationQueryService
+ RecommendationsController(commandService: RecommendationCommandService, queryService: RecommendationQueryService)
+ getRecommendations(userId: Long) : ResponseEntity<List<RecommendationResource>>
+ createRecommendation(resource: CreateRecommendationResource) : ResponseEntity<?>
```

## ChangePasswordUseCase
`com.jouletracker.platform.users.application.usecases`
```text
INTERFACE ChangePasswordUseCase
+ handle(command: ChangePasswordCommand) : Result<String, ApplicationError>
```

## DeactivateUserUseCase
`com.jouletracker.platform.users.application.usecases`
```text
INTERFACE DeactivateUserUseCase
+ handle(command: DeactivateUserCommand) : Result<ManagedUserResult, ApplicationError>
```

## UpdateUserProfileUseCase
`com.jouletracker.platform.users.application.usecases`
```text
INTERFACE UpdateUserProfileUseCase
+ handle(command: UpdateUserProfileCommand) : Result<ManagedUserResult, ApplicationError>
```

## UpdateUserStatusUseCase
`com.jouletracker.platform.users.application.usecases`
```text
INTERFACE UpdateUserStatusUseCase
+ handle(command: UpdateUserStatusCommand) : Result<ManagedUserResult, ApplicationError>
```

## AccountModerationStatus
`com.jouletracker.platform.users.domain.model.valueobjects`
```text
ENUM AccountModerationStatus
+ ACTIVE : AccountModerationStatus
+ SUSPENDED : AccountModerationStatus
+ BANNED : AccountModerationStatus
+ INACTIVE : AccountModerationStatus
+ fromString(rawStatus: String) : AccountModerationStatus
```

## ManagedUserSnapshot
`com.jouletracker.platform.users.domain.model.valueobjects`
```text
RECORD ManagedUserSnapshot
- id : Long
- email : String
- firstName : String
- lastName : String
- phone : String
- roles : Set<String>
- status : String
- emailVerified : boolean
- deactivatedAt : Instant
+ ManagedUserSnapshot(id: Long, email: String, firstName: String, lastName: String, roles: Set<String>, status: String, emailVerified: boolean, deactivatedAt: Instant)
+ isDeactivated() : boolean
+ isBanned() : boolean
+ isRestricted() : boolean
```

## ManagedUserAccountPort
`com.jouletracker.platform.users.domain.services`
```text
INTERFACE ManagedUserAccountPort
+ findById(userId: Long) : Optional<ManagedUserSnapshot>
+ verifyPassword(userId: Long, rawPassword: String) : boolean
+ updatePassword(userId: Long, newRawPassword: String) : ManagedUserSnapshot
+ updateProfile(userId: Long, firstName: String, lastName: String, phone: String) : ManagedUserSnapshot
+ deactivateAccount(userId: Long, deactivatedAt: Instant) : ManagedUserSnapshot
+ updateAccountStatus(userId: Long, targetStatus: AccountModerationStatus, timestamp: Instant) : ManagedUserSnapshot
```

## IamUserAccountAclAdapter
`com.jouletracker.platform.users.infrastructure.acl`
```text
CLASS IamUserAccountAclAdapter implements/extends ManagedUserAccountPort
- userRepository : UserRepository
- passwordHashingService : PasswordHashingService
+ IamUserAccountAclAdapter(userRepository: UserRepository, passwordHashingService: PasswordHashingService)
+ findById(userId: Long) : Optional<ManagedUserSnapshot>
+ verifyPassword(userId: Long, rawPassword: String) : boolean
+ updatePassword(userId: Long, newRawPassword: String) : ManagedUserSnapshot
+ updateProfile(userId: Long, firstName: String, lastName: String, phone: String) : ManagedUserSnapshot
+ deactivateAccount(userId: Long, deactivatedAt: Instant) : ManagedUserSnapshot
+ updateAccountStatus(userId: Long, targetStatus: AccountModerationStatus, timestamp: Instant) : ManagedUserSnapshot
- requireUser(userId: Long) : User
- toSnapshot(user: User) : ManagedUserSnapshot
```

## UsersController
`com.jouletracker.platform.users.interfaces.rest`
```text
CLASS UsersController
- changePasswordUseCase : ChangePasswordUseCase
- deactivateUserUseCase : DeactivateUserUseCase
- updateUserStatusUseCase : UpdateUserStatusUseCase
- updateUserProfileUseCase : UpdateUserProfileUseCase
+ UsersController(changePasswordUseCase: ChangePasswordUseCase, deactivateUserUseCase: DeactivateUserUseCase, updateUserStatusUseCase: UpdateUserStatusUseCase, updateUserProfileUseCase: UpdateUserProfileUseCase)
+ updateProfile(id: Long, request: UpdateUserProfileRequest, principal: AuthenticatedUserDetails) : ResponseEntity<?>
+ changePassword(id: Long, request: ChangePasswordRequest, principal: AuthenticatedUserDetails) : ResponseEntity<?>
+ deactivateAccount(id: Long, principal: AuthenticatedUserDetails) : ResponseEntity<?>
+ updateUserStatus(id: Long, request: UpdateUserStatusRequest, principal: AuthenticatedUserDetails) : ResponseEntity<?>
- resolveAuthenticatedUserId(principal: AuthenticatedUserDetails) : Long
```

## AdminAlertsComponent
`src/app/admin/presentation/views/admin-alerts/admin-alerts.ts`
```text
CLASS AdminAlertsComponent implements/extends OnInit
- http : HttpClient
- iamApi : IamApi
- translate : TranslateService
- baseUrl
+ users : User[]
+ toastMsg : string | null
+ toastIsError
+ form
+ ngOnInit() : void
+ submit() : void
- t(key: string, fallback: string) : string
```

## AdminDashboardComponent
`src/app/admin/presentation/views/admin-dashboard/admin-dashboard.ts`
```text
CLASS AdminDashboardComponent implements/extends OnInit
- http : HttpClient
- route : ActivatedRoute
- iamApi : IamApi
- iamStore : IamStore
- translate : TranslateService
- baseUrl
+ availableStatuses : readonly UserStatus[]
+ users : User[]
+ clientUsers : User[]
+ selectedTab : 'users' | 'alert' | 'recommendation'
+ notificationMessage : string | null
+ notificationIsError
+ updatingUserIds
+ alertForm
+ recForm
+ ngOnInit() : void
+ loadUsers() : void
+ isCurrentAdmin(user: User) : boolean
+ getUserStatus(user: User) : UserStatus
+ getStatusTranslationKey(status: UserStatus) : string
+ toggleBan(user: User) : void
+ updateUserStatus(user: User, targetStatus: UserStatus) : void
+ submitAlert() : void
+ submitRecommendation() : void
- t(key: string, fallback: string, params: Record<string, string>) : string
- notify(msg: string, isError) : void
```

## AdminRecommendationsComponent
`src/app/admin/presentation/views/admin-recommendations/admin-recommendations.ts`
```text
CLASS AdminRecommendationsComponent implements/extends OnInit
- http : HttpClient
- iamApi : IamApi
- translate : TranslateService
- baseUrl
+ users : User[]
+ toastMsg : string | null
+ toastIsError
+ form
+ ngOnInit() : void
+ submit() : void
- t(key: string, fallback: string) : string
```

## AdminUsersComponent
`src/app/admin/presentation/views/admin-users/admin-users.ts`
```text
CLASS AdminUsersComponent implements/extends OnInit
- iamApi : IamApi
- iamStore : IamStore
- translate : TranslateService
+ availableStatuses : readonly UserStatus[]
+ users : User[]
+ toastMsg : string | null
+ toastIsError
+ updatingUserIds
+ ngOnInit() : void
+ isCurrentAdmin(user: User) : boolean
+ getUserStatus(user: User) : UserStatus
+ getStatusTranslationKey(status: UserStatus) : string
+ toggleBan(user: User) : void
+ updateUserStatus(user: User, targetStatus: UserStatus) : void
- t(key: string, fallback: string, params: Record<string, string>) : string
- showToast(message: string, isError) : void
```

## AlertsStore
`src/app/alerts/application/alerts.store.ts`
```text
CLASS AlertsStore implements/extends OnDestroy
- alertsSignal : Alert[]
+ alerts
- criticalAlertsSignal : Alert[]
- selectedCategorySignal : string
+ selectedCategory
- selectedSortSignal : string
+ selectedSort
- loadingSignal : boolean
+ loading
- updatingIdSignal : number | null
+ updatingId
- errorSignal : string | null
+ error
- shownOverloadModalIds
- pollingHandle : ReturnType<typeof setInterval> | null
+ criticalOverloadAlerts
+ hasCriticalOverload
+ primaryOverloadAlert
+ filteredAlerts
+ totalCount
+ activeCount
+ resolvedCount
- http : HttpClient
- translate : TranslateService
+ hasShownOverloadModal(alertId: number) : boolean
+ markOverloadModalShown(alertId: number) : void
+ constructor(api: AlertsApi, iamStore: IamStore)
+ ngOnDestroy() : void
+ startAutoRefresh(intervalMs: number) : void
+ stopAutoRefresh() : void
+ loadAll() : void
+ refreshSilent() : void
+ loadCriticalAlerts() : void
+ selectCategory(category: string) : void
+ setSort(sort: string) : void
+ markAsRead(id: number) : void
+ markAllAsRead() : void
```

## Alert
`src/app/alerts/domain/model/alert.entity.ts`
```text
CLASS Alert implements/extends BaseEntity
+ id : number
+ userId : number
+ sensorId : number
+ category : AlertType | string
+ deviceId : number
+ deviceName : string
+ location : string
+ thresholdPowerKw : number
+ currentPowerKw : number
+ maintenanceDueDate : string
+ timestamp : string
+ timeAgo : string
+ status : AlertStatus
+ severity : AlertSeverity
+ title : string
+ description : string
+ message : string
+ actionUrl : string
+ read : boolean
+ constructor(props: AlertProps)
+ isCritical() : boolean
+ isMaintenanceOverdue() : boolean
+ daysOverdue() : number
+ formattedMaintenanceDate() : string
+ dynamicMessage() : string
+ device() : string
+ powerKw() : number
```

## AlertAssembler
`src/app/alerts/infrastructure/alert-assembler.ts`
```text
CLASS AlertAssembler
+ toEntity(resource: AlertResource) : Alert
+ toEntities(resources: AlertResource[]) : Alert[]
- formatTimeAgo(timestamp: string) : string
```

## AlertResource
`src/app/alerts/infrastructure/alert-response.ts`
```text
INTERFACE AlertResource extends BaseResource
+ userId : number
+ sensorId : number
+ category : AlertType | string
+ deviceId : number
+ deviceName : string
+ location : string
+ thresholdPowerKw : number
+ currentPowerKw : number
+ maintenanceDueDate : string
+ timestamp : string
+ timeAgo : string
+ status : AlertStatus | string
+ severity : AlertSeverity | string
+ title : string
+ description : string
+ message : string
+ actionUrl : string
+ read : boolean
+ device : string
+ powerKw : number
```

## AlertsApi
`src/app/alerts/infrastructure/alerts-api.ts`
```text
CLASS AlertsApi extends BaseApi
- alertAssembler
- http : HttpClient
- iamStore : IamStore
- userQuery() : string
+ getAlerts() : Observable<Alert[]>
+ getCriticalAlerts() : Observable<Alert[]>
+ getRecentAlerts() : Observable<Alert[]>
+ markAsRead(id: number) : Observable<Alert>
```

## OverloadAlertBannerComponent
`src/app/alerts/presentation/components/overload-alert-banner/overload-alert-banner.component.ts`
```text
CLASS OverloadAlertBannerComponent
+ store : AlertsStore
- router : Router
+ modalOpen : boolean
+ selectedAlert : Alert | null
- localShownModalAlertIds
+ constructor()
+ openModal(alert: Alert) : void
+ closeModal() : void
+ acknowledgeAlert(alert: Alert) : void
+ goToDevices() : void
+ goToAlerts() : void
```

## AlertsViewComponent
`src/app/alerts/presentation/views/alerts-view/alerts-view.component.ts`
```text
CLASS AlertsViewComponent implements/extends OnInit
+ store : AlertsStore
- router : Router
+ categories : string[]
+ ngOnInit() : void
+ selectCategory(category: string) : void
+ onSortChange(sort: string) : void
+ getSeverityIcon(severity: AlertSeverity) : string
+ getPillClass(status: AlertStatus) : string
+ markAsRead(id: number, event: Event) : void
+ markAllAsRead() : void
+ refreshAlerts() : void
+ markAlertAsRead(alert: Alert) : void
+ goToSettings() : void
+ goToRecommendations() : void
```

## AreasStore
`src/app/business/application/areas.store.ts`
```text
CLASS AreasStore
- api : AreasApi
- devicesStore : DevicesStore
- sensorsStore : SensorsStore
- iamStore : IamStore
- _areas : Area[]
+ areas
+ loading : boolean
+ error : string | null
+ areasWithMetrics : AreaMetrics[]
+ totalAreas
+ totalPowerKw
+ totalTodayKwh
+ totalTodayCostSoles
+ topConsumingArea : AreaMetrics | null
+ constructor()
+ loadAreas() : void
+ createArea(payload: Partial<AreaResource>) : Observable<Area>
+ updateArea(id: number, changes: Partial<AreaResource>) : Observable<Area>
+ deleteArea(id: number) : Observable<void>
```

## Area
`src/app/business/domain/model/area.entity.ts`
```text
CLASS Area implements/extends BaseEntity
+ id : number
+ name : string
+ description : string
+ floor : string
+ icon : string
+ userId : number
+ notificationRecipients : readonly string[]
+ constructor(props: AreaProps)
```

## AreaAssembler
`src/app/business/infrastructure/area-assembler.ts`
```text
CLASS AreaAssembler
+ toEntity(resource: AreaResource) : Area
+ toEntities(resources: AreaResource[]) : Area[]
+ toResource(entity: Area) : AreaResource
```

## AreaResource
`src/app/business/infrastructure/area-response.ts`
```text
INTERFACE AreaResource extends BaseResource
+ id : number
+ name : string
+ description : string
+ floor : string
+ icon : string
+ userId : number
+ notificationRecipients : string[]
```

## AreasApi
`src/app/business/infrastructure/areas-api.ts`
```text
CLASS AreasApi extends BaseApi
- assembler
- http : HttpClient
- iamStore : IamStore
- endpoint() : string
- userQuery() : string
+ getAreas() : Observable<Area[]>
+ getAreaById(id: number) : Observable<Area>
+ createArea(payload: Partial<AreaResource>) : Observable<Area>
+ updateArea(id: number, changes: Partial<AreaResource>) : Observable<Area>
+ deleteArea(id: number) : Observable<void>
```

## AreasComparisonChartComponent
`src/app/business/presentation/components/areas-comparison-chart/areas-comparison-chart.component.ts`
```text
CLASS AreasComparisonChartComponent implements/extends OnChanges, AfterViewInit
- translate : TranslateService
- destroyRef : DestroyRef
+ items : AreaMetrics[]
+ chartDirective : BaseChartDirective
+ viewMode : AreaCompareMode
+ selectedAreaAId : number | null
+ selectedAreaBId : number | null
+ barChartType : ChartType
+ barChartOptions : ChartConfiguration['options']
+ barChartData : ChartData<'bar'>
+ constructor()
+ canCompareTwo() : boolean
+ areaA() : AreaMetrics | null
+ areaB() : AreaMetrics | null
+ comparisonInsight() : { leaderName: string; otherName: string; diffKwh: number; diffCost: number; diffPct: number | null; isEqual: boolean; } | null
+ ngAfterViewInit() : void
+ ngOnChanges(changes: SimpleChanges) : void
+ setViewMode(mode: AreaCompareMode) : void
+ onSelectAreaA(areaId: number | string) : void
+ onSelectAreaB(areaId: number | string) : void
+ swapAreas() : void
+ quickPickChip(areaId: number) : void
- syncSelectedAreas() : void
- translateFallback(key: string, fallback: string) : string
- rebuildChart() : void
- buildChartOptions(maxValue: number, mode: AreaCompareMode) : ChartConfiguration['options']
```

## AreasViewComponent
`src/app/business/presentation/views/areas-view/areas-view.component.ts`
```text
CLASS AreasViewComponent
- fb : FormBuilder
+ store : AreasStore
+ showModal : boolean
+ isEditing : boolean
+ editingAreaId : number | null
+ isSubmitting : boolean
+ formError : string | null
+ showDeleteModal : boolean
+ areaToDelete : Area | null
+ recipientChips : string[]
+ recipientDraft : string
+ availableIcons : string[]
+ availableFloors : string[]
- floorKeyMap : Record<string, string>
+ form
+ getFloorKey(floor: string) : string
+ openCreateModal() : void
+ openEditModal(area: Area) : void
+ isEmailValid(email: string) : boolean
+ onRecipientDraftChange(value: string) : void
+ onRecipientKeydown(event: KeyboardEvent) : void
+ addRecipientFromDraft() : void
+ removeRecipientChip(email: string) : void
- commitRecipientsText(raw: string) : void
- syncRecipientsControl(draft: string) : void
+ closeModal() : void
+ saveArea() : void
+ openDeleteModal(area: Area) : void
+ closeDeleteModal() : void
+ confirmDelete() : void
```

## ConsumptionStore
`src/app/consumption/application/consumption.store.ts`
```text
CLASS ConsumptionStore
- api : ConsumptionApi
- iamStore : IamStore
- devicesStore : DevicesStore
- sensorsStore : SensorsStore
- summarySignal : ConsumptionSummary | null
+ summary
- selectedPeriodSignal : 'dia' | 'semana' | 'mes' | 'ano'
+ selectedPeriod
- energyReadingSignal : EnergyReading | null
+ energyReading
- hourlyReadingSignal : EnergyReading | null
+ hourlyReading : EnergyReading
- deviceDistributionsSignal : DeviceDistribution[]
+ deviceDistributions
- comparativeConsumptionsSignal : ComparativeConsumption[]
+ comparativeConsumptions
- consumptionHistoriesSignal : ConsumptionHistory[]
+ consumptionHistories
- monthlyGoalSignal : MonthlyGoal | null
+ monthlyGoal
- monthlyGoalLoadingSignal : boolean
+ monthlyGoalLoading
- monthlyGoalSavingSignal : boolean
+ monthlyGoalSaving
- monthlyGoalErrorSignal : string | null
+ monthlyGoalError
- loadingSignal : boolean
+ loading
- errorSignal : string | null
+ error
+ currentPower
+ periodConsumption
+ totalConsumption
+ periodEstimatedCost
+ estimatedSavings
+ avoidedEmissionsKg
+ formattedPeriodCost
+ formattedEstimatedSavings
+ liveDeviceDistributions : DeviceDistribution[]
+ constructor()
+ loadAll() : void
+ loadMonthlyGoal() : void
+ saveMonthlyGoal(targetKwh: number, year: number, month: number, onSuccess: () => void) : void
+ deleteMonthlyGoal(onSuccess: () => void) : void
+ setPeriod(period: 'dia' | 'semana' | 'mes' | 'ano') : void
+ loadEnergyReadings(period: 'dia' | 'semana' | 'mes' | 'ano') : void
```

## ConsumptionSummary
`src/app/consumption/domain/model/consumption-summary.entity.ts`
```text
CLASS ConsumptionSummary implements/extends BaseEntity
+ id : number
+ totalConsumption : number
+ totalConsumptionDiff : number
+ totalConsumptionDiffLabel : string
+ periodConsumption : number
+ periodConsumptionDiff : number
+ currentPower : number
+ activeDevicesCount : number
+ baselineMonthlyKwh : number
+ savedKwhWeekly : number
+ savedKwhMonthly : number
+ constructor(props: ConsumptionSummaryProps)
+ estimatedCost() : number
+ periodEstimatedCost() : number
+ estimatedSavings() : number
+ avoidedEmissionsKg() : number
+ avoidedEmissionsEquivalence() : string
```

## MonthlyGoal
`src/app/consumption/domain/model/monthly-goal.entity.ts`
```text
CLASS MonthlyGoal implements/extends BaseEntity
+ id : number
+ userId : number
+ targetKwh : number
+ year : number
+ month : number
+ currentKwh : number
+ progressPercentage : number
+ remainingKwh : number
+ exceeded : boolean
+ constructor(props: MonthlyGoalProps)
+ clampedProgress() : number
+ statusLevel() : 'normal' | 'warning' | 'exceeded'
+ formattedPeriod() : string
+ exceededByKwh() : number
```

## ConsumptionApi
`src/app/consumption/infrastructure/consumption-api.ts`
```text
CLASS ConsumptionApi extends BaseApi
- summaryAssembler
- readingAssembler
- distributionAssembler
- comparativeAssembler
- historyAssembler
- monthlyGoalAssembler
- http : HttpClient
- iamStore : IamStore
- userQuery() : string
- getCurrentUserId() : number
- withUser(endpoint: string, extraQuery) : string
+ getSummary(period: 'dia' | 'semana' | 'mes' | 'ano') : Observable<ConsumptionSummary | null>
+ getEnergyReadings(period: 'dia' | 'semana' | 'mes' | 'ano') : Observable<EnergyReading>
+ getDeviceDistribution(period: 'dia' | 'semana' | 'mes' | 'ano') : Observable<DeviceDistribution[]>
+ getComparativeConsumption(period: 'dia' | 'semana' | 'mes' | 'ano') : Observable<ComparativeConsumption[]>
+ getConsumptionHistory(period: 'dia' | 'semana' | 'mes' | 'ano') : Observable<ConsumptionHistory[]>
+ getCurrentMonthlyGoal(userId: number) : Observable<MonthlyGoal | null>
+ createMonthlyGoal(payload: Omit<CreateMonthlyGoalPayload, 'userId'> & { userId?: number }) : Observable<MonthlyGoal>
+ updateMonthlyGoal(id: number, payload: UpdateMonthlyGoalPayload) : Observable<MonthlyGoal>
+ deleteMonthlyGoal(id: number) : Observable<void>
```

## MonthlyGoalAssembler
`src/app/consumption/infrastructure/consumption-assembler.ts`
```text
CLASS MonthlyGoalAssembler
+ toEntity(resource: MonthlyGoalResource) : MonthlyGoal
+ toEntities(resources: MonthlyGoalResource[]) : MonthlyGoal[]
```

## MonthlyGoalModalComponent
`src/app/consumption/presentation/components/monthly-goal-modal/monthly-goal-modal.component.ts`
```text
CLASS MonthlyGoalModalComponent implements/extends OnChanges
- translate : TranslateService
+ isOpen : boolean
+ goal : MonthlyGoal | null
+ saving : boolean
+ errorMessage : string | null
+ closeModal
+ saveGoal
+ deleteGoal
+ targetKwhInput : number
+ yearInput : number
+ monthInput : number
+ validationError : string | null
+ ngOnChanges(changes: SimpleChanges) : void
+ onSubmit() : void
+ onDelete() : void
+ onClose() : void
```

## MonthlyGoalWidgetComponent
`src/app/consumption/presentation/components/monthly-goal-widget/monthly-goal-widget.component.ts`
```text
CLASS MonthlyGoalWidgetComponent
+ store : ConsumptionStore
+ modalOpen : boolean
+ openModal() : void
+ closeModal() : void
+ handleSaveGoal(payload: MonthlyGoalFormSubmit) : void
+ handleDeleteGoal() : void
```

## ConsumptionViewComponent
`src/app/consumption/presentation/views/consumption-view/consumption-view.component.ts`
```text
CLASS ConsumptionViewComponent
+ store : ConsumptionStore
```

## DevicesStore
`src/app/devices/application/devices.store.ts`
```text
CLASS DevicesStore
- devicesSignal : Device[]
+ devices
- summarySignal : DeviceSummary | null
+ summary
- searchTermSignal : string
+ searchTerm
- selectedCategorySignal : string
+ selectedCategory
- selectedSortSignal : string
+ selectedSort
- loadingSignal : boolean
+ loading
- errorSignal : string | null
+ error
- iamStore : IamStore
+ filteredDevices
+ connectedDevices
+ waitingDevices
+ totalPowerKw
+ powerDiffVsYesterdayLabel
+ estimatedCostSoles
+ costDiffVsMonthLabel
+ co2AvoidedKg
+ treeEquivalence
+ deviceLimit
+ deviceCount
+ canAddDevice
+ constructor(api: DevicesApi)
+ loadAll() : void
+ setSearchTerm(term: string) : void
+ selectCategory(category: string) : void
+ setSort(sort: string) : void
+ getDeviceById(id: number) : Device | undefined
+ createDevice(newDevice: Partial<DeviceResource>) : Observable<Device>
+ updateDevice(id: number, changes: Partial<DeviceResource>) : Observable<Device>
+ deleteDevice(id: number) : Observable<void>
```

## DeviceSummary
`src/app/devices/domain/model/device-summary.entity.ts`
```text
CLASS DeviceSummary implements/extends BaseEntity
+ id : number
+ connectedDevices : number
+ waitingDevices : number
+ totalPowerKw : number
+ powerDiffVsYesterday : number
+ powerDiffVsYesterdayLabel : string
+ costDiffVsMonth : number
+ costDiffVsMonthLabel : string
+ savedKwhMonthly : number
- _estimatedCostSoles : number
+ constructor(props: DeviceSummaryProps)
+ estimatedCostSoles() : number
+ co2AvoidedKg() : number
+ treeEquivalence() : string
```

## Device
`src/app/devices/domain/model/device.entity.ts`
```text
CLASS Device implements/extends BaseEntity
+ id : number
+ name : string
+ location : string
+ category : string
+ status : DeviceStatus
+ currentPowerKw : number
+ powerLimitKw : number
+ maintenanceDueDate : string
+ todayKwh : number
+ lastActivity : string
+ constructor(props: DeviceProps)
+ todayCostSoles() : number
+ formattedCurrentPower() : string
```

## DevicesApi
`src/app/devices/infrastructure/devices-api.ts`
```text
CLASS DevicesApi extends BaseApi
- deviceAssembler
- summaryAssembler
- http : HttpClient
- iamStore : IamStore
- userQuery() : string
+ getDevices() : Observable<Device[]>
+ getDeviceById(id: number) : Observable<Device>
+ createDevice(device: Partial<DeviceResource>) : Observable<Device>
+ updateDevice(id: number, partialDevice: Partial<DeviceResource>) : Observable<Device>
+ getDeviceSummary() : Observable<DeviceSummary | null>
+ deleteDevice(id: number) : Observable<void>
```

## DeviceAssembler
`src/app/devices/infrastructure/devices-assembler.ts`
```text
CLASS DeviceAssembler
+ toEntity(resource: DeviceResource) : Device
+ toEntities(resources: DeviceResource[]) : Device[]
```

## DeviceFormComponent
`src/app/devices/presentation/views/device-form/device-form.component.ts`
```text
CLASS DeviceFormComponent implements/extends OnInit
- fb : FormBuilder
- route : ActivatedRoute
- router : Router
+ store : DevicesStore
- api : DevicesApi
+ sensorsStore : SensorsStore
+ areasStore : AreasStore
- translate : TranslateService
- categoryKeyMap : Record<string, string>
+ categories : string[]
+ iconOptions
- userPickedIcon
+ isEditMode
+ deviceId
+ initialSensorId : number | null
+ device : Device | null
+ loading : boolean
+ submitting : boolean
+ errorMessage : string | null
+ form
+ availableSensors : Sensor[]
+ selectedSensor : Sensor | undefined
+ getCategoryKey(cat: string) : string
+ getStatusKey(status: string) : string
+ ngOnInit() : void
+ selectIcon(iconId: string) : void
+ selectedIconOption() : DeviceIconOption
- populateForm(dev: Device) : void
+ onSubmit() : void
- syncSensorAssignment(deviceId: number, devName: string, devCat: string, newSensorId: number | null) : void
+ onCancel() : void
```

## DevicesViewComponent
`src/app/devices/presentation/views/devices-view/devices-view.component.ts`
```text
CLASS DevicesViewComponent
- router : Router
+ store : DevicesStore
+ sensorsStore : SensorsStore
+ iamStore : IamStore
- translate : TranslateService
+ deviceLimit
+ deviceCount
+ canAddDevice
- categoryKeyMap : Record<string, string>
+ selectedDevice : Device | null
+ showDeleteModal : boolean
+ isProcessing : boolean
+ deviceLimitLabel() : string
+ getCategoryKey(cat: string) : string
+ getStatusKey(status: string) : string
+ categories() : string[]
+ addDevice() : void
+ getSensorForDevice(deviceId: number) : Sensor | undefined
+ getDeviceIcon(device: Device) : DeviceIconOption
+ hasNoReading(deviceId: number) : boolean
+ openDeleteModal(device: Device) : void
+ closeDeleteModal() : void
+ confirmDeleteDevice() : void
+ onSearch(term: string) : void
+ selectCategory(category: string) : void
+ onSortChange(sort: string) : void
+ goToSettings() : void
+ goToRecommendations() : void
+ editDevice(id: number) : void
+ getStatusClass(status: string) : string
+ formatPower(powerKw: number) : string
```

## IamStore
`src/app/iam/application/iam.store.ts`
```text
CLASS IamStore
- iamApi : IamApi
- router : Router
- storageKey
- _currentUser : User | null
+ currentUser
+ isSignedIn
+ isAuthenticated
+ isAdmin
+ isBusiness
+ isHomeowner
+ isBanned
+ currentRole
+ currentUserId
+ currentPlan : SubscriptionPlan | null
- _subscriptionStatus : string | null
+ subscriptionStatus
+ isSubscriptionCancelled
+ hasActivePlan : boolean
+ hasPlusAccess
+ hasProAccess
+ deviceLimit
+ sensorLimit
+ canAccessSensors
+ historyDaysLimit
+ constructor()
- refreshSessionFromBackend() : void
+ signIn(command: SignInCommand) : Observable<unknown>
+ signUp(command: SignUpCommand) : Observable<unknown>
+ deactivateCurrentAccount() : Observable<void>
+ signOut() : void
- clearSessionOnly() : void
+ startPlanCheckout(plan: SubscriptionPlan) : Observable<CheckoutSessionResponse>
+ confirmPlanCheckout(sessionId: string) : Observable<SubscriptionResource>
+ cancelPlanSubscription() : Observable<SubscriptionResource>
- syncSubscriptionFromBackend() : void
- applySubscriptionPlan(subscription: SubscriptionResource, options: { fromSync?: boolean }) : void
- setSessionPlan(plan: SubscriptionPlan | null) : void
+ updatePlan(newPlan: SubscriptionPlan) : void
+ updatePersonalProfile(payload: { firstName: string; lastName: string; phone?: string | null; }) : Observable<User>
+ updateProfile(changes: Partial<User>) : void
- persistSession(user: User) : void
- restoreSession() : User | null
- isValidJwtToken(token: string) : boolean
```

## User
`src/app/iam/domain/model/user.entity.ts`
```text
INTERFACE User
+ id : number
+ name : string
+ firstName : string
+ lastName : string
+ email : string
+ role : UserRole | string
+ token : string
+ verified : boolean
+ status : UserStatus
+ banned : boolean
+ plan : SubscriptionPlan | null
+ phone : string
+ home : UserHome
+ business : UserBusiness
+ notifications : UserNotifications
```

## IamApi
`src/app/iam/infrastructure/iam-api.ts`
```text
CLASS IamApi
- http : HttpClient
- baseUrl
+ signIn(request: SignInRequest) : Observable<SignInResponse>
+ signUp(request: SignUpRequest) : Observable<SignUpResponse>
+ verifyEmail(token: string) : Observable<User>
+ resendVerification(email: string) : Observable<MessageResponse>
+ forgotPassword(email: string) : Observable<MessageResponse>
+ resetPassword(token: string, newPassword: string) : Observable<MessageResponse>
+ changePassword(userId: number, currentPassword: string, newPassword: string) : Observable<void>
+ deactivateAccount(userId: number) : Observable<void>
+ updateUserStatus(userId: number, status: UserStatus) : Observable<User>
+ getUsers() : Observable<User[]>
+ getUserById(userId: number) : Observable<User>
+ updatePersonalProfile(userId: number, payload: { firstName: string; lastName: string; phone?: string | null }) : Observable<User>
+ getCurrentSubscription() : Observable<SubscriptionResource>
+ createCheckoutSession(plan: SubscriptionPlan) : Observable<CheckoutSessionResponse>
+ confirmCheckoutSession(sessionId: string) : Observable<SubscriptionResource>
+ cancelSubscription() : Observable<SubscriptionResource>
+ updateUserPlan(userId: number, plan: SubscriptionPlan, email: string) : Observable<Partial<User>>
+ updateUserProfile(userId: number, changes: Partial<User> & { password?: string }) : Observable<Partial<User>>
```

## SubscriptionResource
`src/app/iam/infrastructure/iam-api.ts`
```text
INTERFACE SubscriptionResource
+ userId : number
+ plan : SubscriptionPlan | string | null
+ planCode : string | null
+ status : string
+ currentPeriodStart : string | null
+ currentPeriodEnd : string | null
```

## SignInFormComponent
`src/app/iam/presentation/views/sign-in-form/sign-in-form.ts`
```text
CLASS SignInFormComponent implements/extends OnInit
- fb : FormBuilder
- iamStore : IamStore
- route : ActivatedRoute
- translate : TranslateService
+ errorMessage : string | null
+ infoBannerKey : string | null
+ showResendLink : boolean
+ isLoading : boolean
+ showPassword : boolean
+ loginForm
+ ngOnInit() : void
+ currentEmailQuery() : Record<string, string>
+ togglePasswordVisibility() : void
+ onSubmit() : void
- translateOrFallback(key: string, fallback: string) : string
```

## SignUpFormComponent
`src/app/iam/presentation/views/sign-up-form/sign-up-form.ts`
```text
CLASS SignUpFormComponent implements/extends OnInit
- fb : FormBuilder
- iamStore : IamStore
- router : Router
- route : ActivatedRoute
- translate : TranslateService
+ errorMessage : string | null
+ isLoading : boolean
+ showPassword : boolean
+ showConfirmPassword : boolean
+ registerForm
+ ngOnInit() : void
+ togglePasswordVisibility() : void
+ toggleConfirmPasswordVisibility() : void
+ nameControl()
+ emailControl()
+ passwordControl()
+ confirmPasswordControl()
+ acceptTermsControl()
+ onSubmit() : void
- translateOrFallback(key: string, fallback: string) : string
```

## SensorsStore
`src/app/iot/application/sensors.store.ts`
```text
CLASS SensorsStore
- sensorsSignal : Sensor[]
+ sensors
- profilesSignal : ApplianceProfile[]
+ profiles
- summarySignal : SensorSummary | null
+ summary
- searchTermSignal : string
+ searchTerm
- selectedFilterSignal : string
+ selectedFilter
- selectedSortSignal : string
+ selectedSort
- loadingSignal : boolean
+ loading
- errorSignal : string | null
+ error
+ filteredSensors
+ totalSensorsCount
+ activeSensorsCount
+ monitoredDevicesCount
+ unassignedSensorsCount
+ totalMonitoredPowerKw
+ totalEnergyTodayKwh
- iamStore : IamStore
+ sensorLimit
+ sensorCount
+ canAddSensor
+ constructor(api: SensorsApi)
+ loadAll() : void
+ setSearchTerm(term: string) : void
+ selectFilter(filter: string) : void
+ setSort(sort: string) : void
+ getSensorById(id: number) : Sensor | undefined
+ createSensor(newSensor: Partial<SensorResource>) : Observable<Sensor>
+ updateSensor(id: number, changes: Partial<SensorResource>) : Observable<Sensor>
+ unlinkSensor(id: number) : Observable<Sensor>
+ deleteSensor(id: number) : Observable<void>
```

## ApplianceProfile
`src/app/iot/domain/model/appliance-profile.entity.ts`
```text
CLASS ApplianceProfile implements/extends BaseEntity
+ id : number
+ name : string
+ recommendedDailyKwh : number
+ typicalPowerWatts : string
+ icon : string
+ constructor(props: ApplianceProfileProps)
```

## SensorSummary
`src/app/iot/domain/model/sensor-summary.entity.ts`
```text
CLASS SensorSummary implements/extends BaseEntity
+ id : number
+ totalSensors : number
+ activeSensors : number
+ monitoredDevicesCount : number
+ unassignedSensorsCount : number
+ totalMonitoredPowerKw : number
+ totalEnergyTodayKwh : number
+ constructor(props: SensorSummaryProps)
```

## Sensor
`src/app/iot/domain/model/sensor.entity.ts`
```text
CLASS Sensor implements/extends BaseEntity
+ id : number
+ name : string
+ model : string
+ serialNumber : string
+ status : SensorNetworkStatus
+ currentPowerKw : number
+ todayKwh : number
+ businessAreaId : number | null
+ assignedDeviceId : number | null
+ assignedDeviceName : string | null
+ assignedDeviceCategory : string | null
+ applianceProfileId : number | null
+ applianceProfileName : string | null
+ recommendedDailyKwh : number | null
+ lastSync : string
+ constructor(props: SensorProps)
+ isAssigned() : boolean
+ isOverRecommendedLimit() : boolean
+ todayCostSoles() : number
+ formattedCurrentPower() : string
```

## SensorsApi
`src/app/iot/infrastructure/sensors-api.ts`
```text
CLASS SensorsApi extends BaseApi
- sensorAssembler
- profileAssembler
- summaryAssembler
- http : HttpClient
- iamStore : IamStore
- userQuery() : string
+ getSensors() : Observable<Sensor[]>
+ getSensorById(id: number) : Observable<Sensor>
+ createSensor(sensor: Partial<SensorResource>) : Observable<Sensor>
+ updateSensor(id: number, partialSensor: Partial<SensorResource>) : Observable<Sensor>
+ getApplianceProfiles() : Observable<ApplianceProfile[]>
+ getSensorSummary() : Observable<SensorSummary | null>
+ deleteSensor(id: number) : Observable<void>
```

## SensorAssembler
`src/app/iot/infrastructure/sensors-assembler.ts`
```text
CLASS SensorAssembler
+ toEntity(resource: SensorResource) : Sensor
+ toEntities(resources: SensorResource[]) : Sensor[]
```

## SensorFormComponent
`src/app/iot/presentation/views/sensor-form/sensor-form.component.ts`
```text
CLASS SensorFormComponent implements/extends OnInit
- fb : FormBuilder
- route : ActivatedRoute
- router : Router
+ store : SensorsStore
- api : SensorsApi
- areasApi : AreasApi
- iamStore : IamStore
+ isBusiness
+ areas : Area[]
+ loadingAreas
+ areasLoaded
+ areasError
+ devicesStore : DevicesStore
- translate : TranslateService
+ isEditMode
+ sensorId
+ sensor : Sensor | null
+ loading : boolean
+ submitting : boolean
+ errorMessage : string | null
+ availableModels : string[]
+ form
+ selectedProfile : ApplianceProfile | undefined
+ availableDevices
+ ngOnInit() : void
- populateForm(s: Sensor) : void
+ loadBusinessAreas() : void
+ onDeviceChange() : void
+ onSubmit() : void
+ onCancel() : void
```

## SensorsViewComponent
`src/app/iot/presentation/views/sensors-view/sensors-view.component.ts`
```text
CLASS SensorsViewComponent
- router : Router
+ store : SensorsStore
- iamStore : IamStore
- translate : TranslateService
+ canAccessSensors
+ sensorLimit
+ canAddSensor
+ sensorLimitLabel
+ filters : string[]
- filterKeyMap : Record<string, string>
- categoryKeyMap : Record<string, string>
+ selectedSensor : Sensor | null
+ modalMode : 'unlink' | 'delete' | null
+ isProcessing : boolean
+ getFilterKey(filter: string) : string
+ getCategoryKey(cat: string) : string
+ getStatusKey(status: string) : string
+ onSearch(term: string) : void
+ selectFilter(filter: string) : void
+ onSortChange(sort: string) : void
+ addSensor() : void
+ editSensor(id: number) : void
+ openUnlinkModal(sensor: Sensor) : void
+ openDeleteModal(sensor: Sensor) : void
+ closeModal() : void
+ confirmUnlink() : void
+ confirmDelete() : void
+ getStatusClass(status: string) : string
+ formatPower(powerKw: number) : string
+ getApplianceIcon(name: string | null) : string
```

## RecommendationsStore
`src/app/recommendations/application/recommendations.store.ts`
```text
CLASS RecommendationsStore
- api : RecommendationsApi
- iamStore : IamStore
- devicesStore : DevicesStore
- sensorsStore : SensorsStore
- consumptionStore : ConsumptionStore
- translate : TranslateService
- _items : RecommendationItem[]
- _completedGeneratedIds : Set<number
+ selectedCategory : string
+ selectedImpact : 'all' | RecommendationImpact
+ selectedSort : 'impact' | 'name'
+ isLoading : boolean
+ isSubmitting : boolean
+ errorMessage : string | null
- activeLang : RecommendationLang
+ allRecommendations : RecommendationItem[]
+ availableCategories : string[]
+ filteredRecommendations : RecommendationItem[]
+ topConsumptionRecommendations : RecommendationItem[]
+ metrics : RecommendationMetrics
+ constructor()
+ loadAll(targetUserId: number) : void
+ createRecommendation(payload: CreateRecommendationPayload) : Promise<RecommendationItem | null>
+ setCategory(category: string) : void
+ setImpact(impact: 'all' | RecommendationImpact) : void
+ setSort(sort: 'impact' | 'name') : void
+ toggleCompleted(id: number) : void
- normalizeText(text: string) : string
```

## RecommendationItem
`src/app/recommendations/domain/model/recommendation.entity.ts`
```text
INTERFACE RecommendationItem
+ id : number
+ userId : number
+ title : string
+ description : string
+ estimatedSavingKwh : number
+ estimatedSavingAmount : number
+ category : RecommendationCategory | string
+ completed : boolean
+ createdAt : string
+ deviceName : string
+ consumptionSharePct : number
+ impact : RecommendationImpact
+ icon : string
+ isGenerated : boolean
```

## RecommendationsApi
`src/app/recommendations/infrastructure/recommendations-api.ts`
```text
CLASS RecommendationsApi
- http : HttpClient
- baseUrl
- endpoint
+ getRecommendations(userId: number) : Observable<RecommendationItem[]>
+ createRecommendation(payload: CreateRecommendationPayload) : Observable<RecommendationItem>
- toItem(resource: RecommendationResource) : RecommendationItem
```

## RecommendationsViewComponent
`src/app/recommendations/presentation/views/recommendations-view/recommendations-view.ts`
```text
CLASS RecommendationsViewComponent implements/extends OnInit
+ store : RecommendationsStore
+ iamStore : IamStore
- categoryKeyMap : Record<string, string>
+ impactOptions : ImpactOption[]
+ categories : CategoryOption[]
+ selectedSort
+ getCategoryKey(cat: string) : string
+ getImpactKey(impact: RecommendationImpact | string) : string
+ getCo2Avoided(kwh: number) : number
+ ngOnInit() : void
+ onSelectCategory(value: string) : void
+ onSelectImpact(value: 'all' | RecommendationImpact) : void
+ onToggleCompleted(id: number) : void
+ onSortChange(event: Event) : void
```

## ReportsStore
`src/app/reports/application/reports.store.ts`
```text
CLASS ReportsStore
- api : ReportsApi
- iamStore : IamStore
- _records : ConsumptionRecord[]
+ rate : number
+ applied : FilterRange
+ error : string
+ isLoading : boolean
+ isExporting : boolean
+ historyLimitDays
+ currentPlan
+ filtered
+ dailyAggregated : ConsumptionRecord[]
+ isSingleDayRange : boolean
+ chartSeries : { labels: string[]; values: number[]; isHourly: boolean }
+ total
+ average
+ peak
+ loadInitialData(from: string, to: string) : void
+ applyCustomRange(start: string, end: string) : boolean
+ applyDaysPreset(days: number) : void
+ applyCurrentMonthPreset() : void
+ resetToDefault() : void
+ buildCsvFromFiltered() : string
+ exportCsv() : void
+ buildPrintableReportHtml() : string
+ exportPdf() : void
- triggerBlobDownload(blob: Blob, filename: string) : void
- escapeCsv(value: string) : string
- escapeHtml(value: string) : string
- subtractDays(isoDate: string, days: number) : string
```

## ConsumptionRecord
`src/app/reports/domain/consumption-record.entity.ts`
```text
INTERFACE ConsumptionRecord
+ id : number
+ date : string
+ consumptionKwh : number
+ recordedAt : string
+ deviceName : string
```

## ReportsApi
`src/app/reports/infrastructure/reports-api.ts`
```text
CLASS ReportsApi
- http : HttpClient
- iamStore : IamStore
- baseUrl
+ getConsumptionRecords(from: string, to: string) : Observable<ConsumptionRecord[]>
+ exportConsumptionCsv(from: string, to: string) : Observable<Blob>
- buildQueryString(userId: number | null, from: string, to: string) : string
- toRecord(resource: ConsumptionHistoryResource) : ConsumptionRecord
```

## ReportsViewComponent
`src/app/reports/presentation/views/reports/reports-view.ts`
```text
CLASS ReportsViewComponent implements/extends OnInit
+ store : ReportsStore
+ showFilters : boolean
+ period
+ startDate
+ endDate
+ applied
+ filtered
+ dailyAggregated
+ chartSeries
+ total
+ average
+ peak
+ error
+ isExporting
+ barChartType : ChartType
+ barChartOptions : ChartConfiguration['options']
+ barChartData : ChartData<'bar'
+ historyLimitDays
+ currentPlan
+ canView30Days
+ hasHistoryLimit
+ constructor()
+ rate() : number
+ ngOnInit() : void
+ toggleFilters() : void
- formatGmt5(date: Date) : string
- applyPresetGmt5(days: number) : void
+ selectPeriod() : void
+ applyFilters() : void
+ reset() : void
+ exportCsv() : void
+ exportPdf() : void
```

## HomeConfiguration
`src/app/settings/domain/model/home-configuration.entity.ts`
```text
INTERFACE HomeConfiguration
+ userId : number
+ homeType : HomeType
+ occupants : number
+ location : string
+ tariff : string
+ configured : boolean
```

## MonthlyConsumptionThreshold
`src/app/settings/domain/model/monthly-consumption-threshold.entity.ts`
```text
INTERFACE MonthlyConsumptionThreshold
+ userId : number
+ monthlyLimitKwh : number | null
+ configured : boolean
```

## NotificationPreferences
`src/app/settings/domain/model/notification-preferences.entity.ts`
```text
INTERFACE NotificationPreferences
+ userId : number
+ emailEnabled : boolean
+ whatsappEnabled : boolean
```

## HomeConfigurationApi
`src/app/settings/infrastructure/home-configuration.api.ts`
```text
CLASS HomeConfigurationApi
- http : HttpClient
- endpoint
+ getConfiguration() : Observable<HomeConfiguration>
+ updateConfiguration(configuration: UpdateHomeConfiguration) : Observable<HomeConfiguration>
```

## MonthlyConsumptionThresholdApi
`src/app/settings/infrastructure/monthly-consumption-threshold.api.ts`
```text
CLASS MonthlyConsumptionThresholdApi
- http : HttpClient
- endpoint
+ getThreshold() : Observable<MonthlyConsumptionThreshold>
+ updateThreshold(threshold: UpdateMonthlyConsumptionThreshold) : Observable<MonthlyConsumptionThreshold>
+ getStatus() : Observable<MonthlyConsumptionStatus>
```

## NotificationPreferencesApi
`src/app/settings/infrastructure/notification-preferences.api.ts`
```text
CLASS NotificationPreferencesApi
- http : HttpClient
- endpoint
+ getPreferences() : Observable<NotificationPreferences>
+ updatePreferences(preferences: UpdateNotificationPreferences) : Observable<NotificationPreferences>
```

## MonthlyConsumptionThresholdComponent
`src/app/settings/presentation/components/monthly-consumption-threshold/monthly-consumption-threshold.component.ts`
```text
CLASS MonthlyConsumptionThresholdComponent implements/extends OnInit
- api : MonthlyConsumptionThresholdApi
- iamStore : IamStore
- destroyRef : DestroyRef
+ loading
+ saving
+ loaded
+ saved
+ error : string | null
+ status : MonthlyConsumptionStatus | null
+ monthlyLimit
+ progress
+ ngOnInit() : void
+ loadThreshold(preserveSuccess) : void
+ saveThreshold() : void
```

## ConfigurationViewComponent
`src/app/settings/presentation/views/configuration-view/configuration-view.component.ts`
```text
CLASS ConfigurationViewComponent
- fb : FormBuilder
+ iamStore : IamStore
- iamApi : IamApi
- homeApi : HomeConfigurationApi
- notificationsApi : NotificationPreferencesApi
- router : Router
- translate : TranslateService
+ user
+ currentPlan
+ isBusiness
+ isHomeowner
- splitInitialName
+ profileForm
+ passwordForm
+ homeForm
+ loadingHome
+ homeLoaded
+ homeError : string | null
+ businessForm
+ emailEnabled
+ whatsappEnabled
+ loadingNotifications
+ savingNotifications
+ notificationsLoaded
+ notificationsError : string | null
+ highConsumptionAlerts
+ maintenanceReminders
+ personalizedTips
+ profileMessage : string | null
+ profileError : string | null
+ planMessage : string | null
+ planError : string | null
+ passwordMessage : string | null
+ passwordError : string | null
+ homeMessage : string | null
+ businessMessage : string | null
+ notificationsMessage : string | null
+ toastNotification : { type: 'success' | 'error'; message: string } | null
+ savingProfile : boolean
+ savingPassword : boolean
+ savingHome : boolean
+ savingBusiness : boolean
+ showCancelPlanModal : boolean
+ cancellingPlan : boolean
+ cancelPlanError : string | null
+ showDeactivateModal : boolean
+ deactivatingAccount : boolean
+ deactivateError : string | null
+ showCurrentPass
+ showNewPass
+ showConfirmPass
+ currentPasswordControl()
+ newPasswordControl()
+ confirmPasswordControl()
+ onEscapeKey() : void
+ saveProfile() : void
+ updatePassword() : void
+ constructor()
+ loadHome() : void
+ saveHome() : void
+ saveBusiness() : void
+ loadNotifications() : void
+ saveNotifications() : void
+ openDeactivateModal() : void
+ closeDeactivateModal() : void
+ confirmDeactivateAccount() : void
+ openCancelPlanModal() : void
+ closeCancelPlanModal() : void
+ confirmCancelPlan() : void
+ goToPlans() : void
- translateMessage(key: string, fallback: string) : string
- showToast(type: 'success' | 'error', message: string) : void
```

## HomeViewComponent
`src/app/shared/presentation/views/home-view/home-view.component.ts`
```text
CLASS HomeViewComponent implements/extends OnInit
+ iamStore : IamStore
- route : ActivatedRoute
- router : Router
- translate : TranslateService
+ processingPlan : SubscriptionPlan | null
+ verifyingCheckout : boolean
+ checkoutMessage : string | null
+ checkoutError : string | null
+ showCancelPlanModal : boolean
+ cancellingPlan : boolean
+ plans : PricingPlan[]
+ ngOnInit() : void
+ isCurrentPlan(planId: SubscriptionPlan) : boolean
+ onSelectPlan(planId: SubscriptionPlan) : void
+ openCancelPlanModal() : void
+ closeCancelPlanModal() : void
+ confirmCancelPlan() : void
- confirmCheckoutReturn(sessionId: string) : void
- clearCheckoutQueryParams() : void
```
