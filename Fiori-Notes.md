1. Fiori Launchpad
2. Fiori Elements
SAP UI5
Odata Http
Odata Services
Fiori iOS Native Mobile
Fiori Android Native Mobile - via CPI Mobile Services => Odata Services => SAP Backend
SAP FSE acts as WS for Fiori
Framework : SAP UI5 & Fiori Elements
Web Only View 
When user launches FioriApp from FLP the browser loads very few components, reads ui data from FS to understand user personalization and app personalization, which roles user has.
SAP Gateway used to access OData services of backend.
SAP Web dispatcher: In front of FS to access from internet as a security.
Native Mobile Apps: via Cloud connector.
One entry point : FLP on Cloud. central launchpad

Tools:
Adaptation: UI Theme designer ( logo, corporate branding, classic UI) , UI5 flexibility( personalization, variant, adapt apps, hiding, columns hide...t)
Personas : customize classic UIs
Develop Fiori Apps: web Only ( SAP Web IDE, sAP bAS)
Native Mobile App: Mobile Services,Android Dev Studio, Xcode ( Ios)
RAP: S/4 HANA : 
CAP: CPI
Conversation AI : Natural LanguageChotBot

****** Development Tools ******
SaP Fiori Apps

SAP Fiori App Reference Library: based ECC or S/4 Hana or cloud or underlying db
Simple:
SAP Business Application Studio: S/4 HANA Extensions : multi cloud, no need to install
Local IDE :
Libraries, UI Elements, pre-built, some control ,... annotation, common control
Fiori Element s: library build on SAP UI5, low code, no-code
Fiori Library:  https://fioriappslibrary.hana.ondemand.com/sap/fix/externalViewer/#
Annotation/Metadata : value give 
Odata is starting data source native mobile app.
CAP - REST - Odata service as foundation
Mobile Apps: great for Offline, fast, native looking feel, native device capabilities GPS, Camera, Fingerprint,...etc
                  SDK for Android, SDK for IOS, SAP Mobile development Kit ( for either platform)
Conversational AI : Intelligent Chatbot

SAP Fiori launchpad is the single entry point for all applications and related services
Different degrees of effort required to set up SAP Fiori launchpad for one product
Need to set up roles, navigation, search, notifications, user assistance
SAP Fiori is for selected use cases for the SAP Business Suite

SAP Fiori is the go-to user interface SAP S/4HANA.
Recommendation: embedded, SAP Fiori front-end server

Components of UX: Joy of Use || Functions || Usability
Three focus areas of SAP Fiori 3 : Consistent || Intelligent || Integrated | user efficiency & satisfaction
Fiori Floorplans: List Reports, Object Page, Overview Page, Analytical List Page, Flexible Layout
Integration: S/4 HANA Cloud, SAP Concur, SAP SuccessFactors, SAP Analytics Cloud, SAP Ariba, SAP Fieldglass
Fiori Design Guidelines : https://experience.sap.com/fiori-design/
Embedded Analytics : Analytics on entry pages, Analytics inside transactional and workflow applications
Fiori Building Blocks : 
UI Elements :  Button, dropdown list
Controls : 
Patterns: Responsive Table, Filter bar, Upload collection
Floorplans : Overview page, List report, Object page, Analytical List page, Wizard , Initial Page, Dynamic Page ( Expanded Header, Collapsed Header)
             Flexible Column Layout( 1 column, 2 columns, 3 columns)
Layouts : Dynamic Page - Semantic Page, comparison Pattern, Multi-Instance, Letterboxing, Draft handling, Edit Flow (Local edit mainpage-> Reference Item; Global Edit flow main page -> <- subitem)
Gestures
Colors
Typography
Concepts
Situation handling : XS(Indicators) S(title, date&description; M( context, simple action) , L(extended context, Solution proposals)
Message handling: I, E S, Alert, Confirmation,List of Messages
Notifications: sidebar , bell Icon with count

Hands On design 
Create persona : To be able to effectively manage my supplier portfolio and execute my category strategy, I need all relevant information accessible in one place - easy to consume from everywhere and always upto date.
Firstname Lastname
Buyer, responsible for , Southwest 
About:  nn Years old
        Married, 2 children
        nn years of eperience
        Travels 30%
        Likes Photography,modern art
Works with
      Local strategic/tactical buyer and other ELBS

JOB RESPONSIBILITIES
PAIN POINTS
MAIN GOALS
NEEDS
** Hands on Design **
What is the users main task?
▪ How often does that task come up?
▪ How complicated is the task?
▪ What data is needed to accomplish that task?
▪ How much data can be expected?

ROUTINE TASK: Process-driven activities or exceptions that happen on a regular basis and are quick to handle.
REACTIVE TASK: Reactive incident resolutions (aka “firefighting”) based on an external trigger.
MONITORING TASK: KPI, measure, or status-driven monitoring of the specific domain, as well as information absorption activities with open results.
ANALYTICAL TASK: Root cause analysis and data mining with open results. Basis for strategic planning and forecasting activities.
EXPERT TASK: Planning activities and complex exception handling, as well as design and system configuration activities.
Icon Explorer: https://sapui5.hana.ondemand.com/test-resources/sap/m/demokit/iconExplorer/webapp/index.html#/overview/SAP-icons/
Icons: Pixel based & Font based
UI Theme desinger
UI5 Web Components home page: https://sap.github.io/ui5-webcomponents
Card Explorer: https://ui5.sap.com
OpenUI5: https://openui5.org
Accelerating App Development with SAP Fiori Elements
        































********** Courses ***********
SAP Fiori Overview: Design, Develop and Deploy: https://open.sap.com/courses/fiori3/items/1ijMLJKf9isBLCTiiK7p52
SAP Fiori for iOS - An Introduction: https://open.sap.com/courses/ios1
Understanding SAP Fiori Launchpad : https://open.sap.com/courses/fiops1
Developing Web Apps with SAPUI5: https://open.sap.com/courses/ui51
Different degrees of effort required to set up SAP Fiori launchpad for one product:
On-premise products: Introduction to Mobile Solution Development :https://open.sap.com/courses/mobile1

**** TBD ****
1. [Rapid Content Activation on Fiori: Services, Roles, Tiles, Catalogs, Odata, UI5](https://blogs.sap.com/2019/03/16/fiori-for-s4hana-new-rapid-content-activation-on-s4hana-1809-1709-part-4-customize-transport/) : Is it available on ECC?
2. [Launchpad Content Manager](https://blogs.sap.com/2019/07/22/new-sap-fiori-launchpad-content-manager-tool-available-for-s4hana-1709-and-1809-customers/)




