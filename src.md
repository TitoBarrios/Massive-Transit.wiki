# src

Source code folder, here we have every functional part of the program.  

## Structure

**main.java.com.titobarrios**

### App

### constants
- [Revenue](../Revenue)
- [Value](../Value)
- [VType](../VType)

### controller
- [AdminCtrl](../AdminCtrl)
- [CouponCtrl](../CouponCtrl)
- [RevenueCtrl](../RevenueCtrl)
- [RouteSeqCtrl](../RouteSeqCtrl)
- [SubscriptionCtrl](../SubscriptionCtrl)
- [TicketCtrl](../TicketCtrl)
- [VehicleCtrl](../VehicleCtrl)

### db
- [Archive](../Archive)
- [CurrentDate](../CurrentDate)
- [DB](../DB)

### exception
- [ElementNotFoundException](../ElementNotFoundException)
- [InvalidCredentialsException](../InvalidCredentialsException)
- [NotAffordableException](../NotAffordableException)
- [RepeatedUserException](../RepeatedUserException)

### model
- **interfaces**
  - [Id](../Id)
- [Account](../Account)
- [Admin](../Admin)
- [Airplane](../Airplane)
- [Bus](../Bus)
- [Company](../Company)
- [Coupon](../Coupon)
- [Route](../Route)
- [RouteSequence](../RouteSequence)
- [Ship](../Ship)
- [Subscription](../Subscription)
- [Ticket](../Ticket)
- [TravelBus](../TravelBus)
- [User](../User)
- [Vehicle](../Vehicle)

### services
- [AccountsServ](../AccountServ)
- [CouponServ](../CouponServ)
- [FinancesServ](../FinancesServ)
- [RouteSeqServ](../RouteSeqServ)
- [SubscriptionServ](../SubscriptionServ)
- [VehicleServ](../VehicleServ)

### utils
- [ArraysUtil](../ArraysUtil)
- [Converter](../Converter)
- [LaboralDays](../LaboralDays)
- [LogIn](../LogIn)
- [Maths](../Maths)
- [RevenueUtil](../RevenueUtil)
- [Wallet](../Wallet)

### view
#### [Console](../Console)
#### admin
- **archive**
  - [ArchiveAMenu](../ArchiveAMenu)
- **companies**
  - [CompaniesA](../CompaniesA)
  - [CompaniesAMenu](../CompaniesAMenu)
  - [SearchCompanyA](../SearchCompanyA)
- **coupons**
  - [CouponsA](../CouponsA)
  - [CouponsAMenu](../CouponsAMenu)
  - [SearchCouponA](../SearchCouponA)
- **revenue**
  - [RevenueAMenu](../RevenueAMenu)
  - [RevenuePerCompanyA](../RevenuePerCompany)
  - [RevenuePerUserA](../RevenuePerUserA)
  - [SearchRMenuA](../SearchRMenuA)
  - [TotalRevenueA](../TotalRevenueA)
- **route_seqs**
  - [RouteSeqAMenu](../RouteSeqAMenu)
  - [RouteSeqsA](../RouteSeqsA)
  - [SearchRouteSeqA](../SearchRouteSeqA)
- **users**
  - [SearchUserA](../SearchUserA)
  - [UsersA](../UsersA)
  - [UsersAMenu](../UsersAMenu)
- **vehicles**
  - [SearchVehicleA](../SearchVehicleA)
  - [VehiclesA](../VehiclesA)
  - [VehiclesAMenu](../VehiclesAMenu)
- [AdminMainMenu](../AdminMainMenu)

#### company
- **coupons**
  - [CMainMenu](../CMainMenu)
  - [CreateCoupon](../CreateCoupon)
  - [DeleteCoupon](../DeleteCoupon)
  - [EditCoupon](../EditCoupon)
  - [MyCoupons](../MyCoupons)
- **financial_data**
  - [Finances](../Finances)
- **route_seqs**
  - [CreateRouteSeq](../CreateRouteSeq)
  - [DeleteRouteSeq](../DeleteRouteSeq)
  - [EditRouteSeq](../EditRouteSeq)
  - [MyRouteSeqs](../MyRouteSeqs)
  - [RSMainMenu](../RSMainMenu)
- **vehicles**
  - [CreateVehicle](../CreateVehicle)
  - [DeleteVehicle](../DeleteVehicle)
  - [EditVehicle](../EditVehicle)
  - [MyVehicles](../MyVehicles)
  - [VMainMenu](../VMainMenu)
- [LogInMenu](../LogInMenu-(company))
- [MainMenu](../MainMenu-(company))
- [Register](../Register-(company))

#### home
- [AdminLogIn](../AdminLogIn)
- [CompanyMenu](../CompanyMenu)
- [Exit](../Exit)
- [Home](../Home-(home))
- [Routes](../Routes)

#### user
- **subscription**
  - [CreateSubscription](../CreateSubscription)
  - [DeleteSubscription](../DeleteSubscription)
  - [MySubscriptions](../MySubscriptions)
  - [SMainMenu](../SMainMenu)
- [History](../History)
- [LogInMenu](../LogInMenu-(user))
- [MainMenu](../MainMenu-(user))
- [Profile](../Profile)
- [Register](../Register-(user))
- [Relationships](../Relationships)
- [TicketMenu](../TicketMenu)
- [WalletMenu](../WalletMenu)

_resources_
- [config.properties](../config.properties)
- [default.properties](../default.properties)