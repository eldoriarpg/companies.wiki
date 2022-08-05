```yaml
# Logging level. Don't change until asked to. Might spam your log.
debug: INFO
# Settings for companies
companySettings:
  ==: de.eldoria.companies.configuration.elements.CompanySettings
  # Hours to deliver a order after accepting it
  deliveryHours: 48
  # Price to found a new company
  foudingPrice: 20000.0
  # Price to rename a company
  renamePrice: 10000.0
  # Number of orders to subtract when a order expires
  expiredOrderPenalty: 3
  # Numers of orders to subtract when a order get aborted
  abortedOrderPenalty: 3
  # Manage company level. this can be done ingame and it is highly advised to do so.
  level:
  - ==: de.eldoria.companies.configuration.elements.companylevel.CompanyLevel
    levelName: Small Company
    requirement:
      ==: de.eldoria.companies.configuration.elements.companylevel.LevelRequirement
      orderCount: 0
      earnedMoney: 0.0
      deliveredItems: 0
      memberCount: 0
    settings:
      ==: de.eldoria.companies.configuration.elements.companylevel.LevelSettings
      maxMembers: 2
      maxOrders: 3
  - ==: de.eldoria.companies.configuration.elements.companylevel.CompanyLevel
    levelName: Large Company
    requirement:
      ==: de.eldoria.companies.configuration.elements.companylevel.LevelRequirement
      orderCount: 2
      earnedMoney: 0.0
      deliveredItems: 0
      memberCount: 0
    settings:
      ==: de.eldoria.companies.configuration.elements.companylevel.LevelSettings
      maxMembers: 20
      maxOrders: 5
# Settings for users
userSettings:
  ==: de.eldoria.companies.configuration.elements.UserSettings
  # The default amount of orders a user can have. Can be overridden with companies.orders.limit.x
  maxOrders: 7
# Settings for order creation
orderSetting:
  ==: de.eldoria.companies.configuration.elements.OrderSettings
  # Max amount of items of all materials combined
  maxItems: 512
  # max amount of different materials in one order
  maxMaterials: 5
  # The amount of hours until a unclaimed order gets removed.
  maxUnclaimedHours: 168
generalSettings:
  ==: de.eldoria.companies.configuration.elements.GeneralSettings
  # The amount in minutes, when the plugin should check for expired orders
  orderCheckInterval: 60
  # The language to use
  language: en_US
databaseSettings:
  ==: de.eldoria.companies.configuration.elements.DatabaseSettings
  # The storage type. Valid storage types are: SQLITE, MARIADB and POSTGRES.
  storageType: MARIADB
  host: localhost
  port: '3306'
  user: root
  password: root
  database: public
  # Adjust this when using postgres
  schema: public
```