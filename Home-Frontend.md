Welcome to the Kraftwerk Simulator Wiki!

You will start with three files
* Powergrid (Contains the Backend)
* KraftwerkFrontend (Contains the Frontend)
* ConsumerEndpoint (Contains the Consumer Bot)

You will find the solution for the Program in the KraftwerkFrontend folder.

Frontened Interface:
* Start/Stop Button: Stops/Starts the entire backend, while its stopped, Producers and Consumers can't change the energy value even if they call the 
  endpoint 
* Reset Button: Resets everything to start values, unregisters every current Producer and Consumer in the Powergrid
* Select your Member - Dropdown: Lists all registered Consumers, by choosing one, you will be able to change the amount in this consumer cluster to 
  increase or decrease the amount they consume. You can do so by changing the value in the input field next to it and pressing "Save"
* The password input field is necessary to be filled in for the functions of the frontend to work. The password is:
           
       Password: wd2024

* The Powerplant icon and Consumer icon: Display the current registered members
* Stop ad midnight - Checkbox: Ticking this checkbox will make the program pause during midnight, pressing start will resume the program.
* The Time: Displays the current day time of the simulation
