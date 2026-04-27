# APBD-tut7-ang-19
I created this application based on layerd logical architecture
class AppointmentService
this class is for handling Business logic and data access. Firstly I put all it's code inside of Controller class but because of it class became unnecessery big and structure of code was hard to look at. Thanks to interface IAppointmentService it gets to know how the data is fetched without it, it would only knew what methods are availabble

class AppointmentController
entry point for the API it's main responsibility is handling HTTP connection layer and act as a bridge between client and Service layer. It maps HTTP verbs(GET,POST,PUT,DELETE) to specyfic methods. TThanks to receving IAppointmentService cotroller dosen't need to know the implementation details of the service.

ServiceResult class
well this class is my "exception handler". Service returns a ServiceResult object which tells controller "it succeeded" or "it failed", then cotroller simply maps this result to the appropriate HTTP status code

I wached carefully to make every method Asynchronus thaa interacted with the database. Server is not blocked while it executes a query. It can handle other incoming requests during this time.
