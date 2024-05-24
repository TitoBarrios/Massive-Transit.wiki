# Massive Transit V1.4 - Wiki Index
## What is this repository about?
This is a Java program that uses Maven, Spring Boot and BCrypt technologies using OOP, MVC and complex algorithms to work.  
  
Massive Transit is a program that will help you as a user, to schedule tickets and buy them, gift tickets to other people, you can use your preferred coupon to save money and see the information about every ticket you have bought.  
If you are a company you can create route sequences, vehicles and coupons to sell them to the public, see every financial information you need for your company and manage your created objects.

## Features
Secure log in and sign in using BCrypt password encoding.  
Soft delete.  
Simulated data base.  
Properties file for configuration and default information.  
Maven management.  

### Users
- Log in and sign in.
- Profile.
- Virtual money management.
- See the route sequences available.
- Create tickets based on the user's preferences and money.
- Subscribe to buy tickets automatically.
- Gift tickets to other people.
- Redeem coupons.
- Tickets history and status.

### Companies:
- Log in and sign in.
- Financial data (Every statistic and useful information).
- Route Sequences, vehicles and coupons creation, editing and deletion.

### Administrator:
- Log-In.
- Manage every user and company created.
- Search specific accounts to manage.
- See every financial information about the program.

## Index
Wiki page links organized under the structure of the program to understand it.  
  
_**[src](../src)**_  
  
_[main-java-com-titobarrios](../main-java-com-titobarrios)_  

### [App](../App)  

### [constants](../constants)
- [Revenue](../Revenue)
- [Value](../Value)
- [VType](../VType)

### [controller](../controller)
- [AdminCtrl](../AdminCtrl)
- [CouponCtrl](../CouponCtrl)
- [RevenueCtrl](../RevenueCtrl)
- [RouteSeqCtrl](../RouteSeqCtrl)
- [SubscriptionCtrl](../SubscriptionCtrl)
- [TicketCtrl](../TicketCtrl)
- [VehicleCtrl](../VehicleCtrl)

### [db](../db)
- [Archive](../Archive)
- [CurrentDate](../CurrentDate)
- [DB](../DB)

### [exception](../exception)
- [ElementNotFoundException](../ElementNotFoundException)
- [InvalidCredentialsException](../InvalidCredentialsException)
- [NotAffordableException](../NotAffordableException)
- [RepeatedUserException](../RepeatedUserException)

### [model](../model)
- **[interfaces](../interfaces)**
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

### [services](../services)
- [AccountsServ](../AccountServ)
- [CouponServ](../CouponServ)
- [FinancesServ](../FinancesServ)
- [RouteSeqServ](../RouteSeqServ)
- [SubscriptionServ](../SubscriptionServ)
- [VehicleServ](../VehicleServ)

### [utils](../utils)
- [ArraysUtil](../ArraysUtil)
- [Converter](../Converter)
- [LaboralDays](../LaboralDays)
- [LogIn](../LogIn)
- [Maths](../Maths)
- [RevenueUtil](../RevenueUtil)
- [Wallet](../Wallet)

### [view](../view)
#### [Console](../Console)
#### [admin](../admin)
- **[archive](../archive)**
  - [ArchiveAMenu](../ArchiveAMenu)
- **[companies](../companies)**
  - [CompaniesA](../CompaniesA)
  - [CompaniesAMenu](../CompaniesAMenu)
  - [SearchCompanyA](../SearchCompanyA)
- **[coupons](../coupons-(admin))**
  - [CouponsA](../CouponsA)
  - [CouponsAMenu](../CouponsAMenu)
  - [SearchCouponA](../SearchCouponA)
- **[revenue](../revenue)**
  - [RevenueAMenu](../RevenueAMenu)
  - [RevenuePerCompanyA](../RevenuePerCompany)
  - [RevenuePerUserA](../RevenuePerUserA)
  - [SearchRMenuA](../SearchRMenuA)
  - [TotalRevenueA](../TotalRevenueA)
- **[route_seqs](../route_seqs-(admin))**
  - [RouteSeqAMenu](../RouteSeqAMenu)
  - [RouteSeqsA](../RouteSeqsA)
  - [SearchRouteSeqA](../SearchRouteSeqA)
- **[users](../users)**
  - [SearchUserA](../SearchUserA)
  - [UsersA](../UsersA)
  - [UsersAMenu](../UsersAMenu)
- **[vehicles](../vehicles-(admin))**
  - [SearchVehicleA](../SearchVehicleA)
  - [VehiclesA](../VehiclesA)
  - [VehiclesAMenu](../VehiclesAMenu)
- [AdminMainMenu](../AdminMainMenu)

#### [company](../company)
- **[coupons](../coupons-(company))**
  - [CMainMenu](../CMainMenu)
  - [CreateCoupon](../CreateCoupon)
  - [DeleteCoupon](../DeleteCoupon)
  - [EditCoupon](../EditCoupon)
  - [MyCoupons](../MyCoupons)
- **[financial_data](../financial_data)**
  - [Finances](../Finances)
- **[route_seqs](../route_seqs-(company))**
  - [CreateRouteSeq](../CreateRouteSeq)
  - [DeleteRouteSeq](../DeleteRouteSeq)
  - [EditRouteSeq](../EditRouteSeq)
  - [MyRouteSeqs](../MyRouteSeqs)
  - [RSMainMenu](../RSMainMenu)
- **[vehicles](../vehicles-(company))**
  - [CreateVehicle](../CreateVehicle)
  - [DeleteVehicle](../DeleteVehicle)
  - [EditVehicle](../EditVehicle)
  - [MyVehicles](../MyVehicles)
  - [VMainMenu](../VMainMenu)
- [LogInMenu](../LogInMenu-(company))
- [MainMenu](../MainMenu-(company))
- [Register](../Register-(company))

#### [home](../home-(view))
- [AdminLogIn](../AdminLogIn)
- [CompanyMenu](../CompanyMenu)
- [Exit](../Exit)
- [Home](../Home-(home))
- [Routes](../Routes)

#### [user](../user)
- **[subscription](../subscription)**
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

_[resources](../resources)_  
- [config.properties](../config.properties)
- [default.properties](../default.properties)

## Dependencies
The dependencies used on this project are the following:
- PropCtrl: version 0.1.
- spring-boot-starter-security: version 3.3.0.
- javaee-web-api: version 7.0.

## Roadmap
Features to be included. Priority: Highest - Lowest.
- My SQL data base.
- Java IU using Swing.
- Functional Website.