GWL has developed calendar interface to facilitate the developers who are developing calendar application.
In this interface, the user will get an option to select year, month, date, day and time.
UI is divided into there layers:-
First layer is the slider for selecting year and mont.
Second layer is the slider for selecting date and day.
At the bottom grilled layout is used for displaying time in the interval of 30 min.

Drag all files under GWLCalender folder into your project. 

Use code :  
    GWLCalenderVC *aGWLCalenderVC = [[GWLCalenderVC alloc] init];
    [aGWLCalenderVC initializeController:self timeIntervel:30 completion:^(NSDate *dateObject)        {
      // here you will get selected date(dateObject) 
    }];

 
// You can set time interval in seconds by default it is 30. 
     timeIntervel:30
