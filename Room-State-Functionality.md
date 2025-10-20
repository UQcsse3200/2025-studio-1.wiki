# Room State
The code related to room state functionality is integrated within ```GameArea.java``` and all the concrete classes implementing it. The main functionality is event-driven and static variables. Static variables are usually avoided, so each room has only a single static variable related to it's room state and its respective static setter to limit the use of global variables.

The static setters & variables are identical in each room. In Java, if you have a static variable and setter in an abstract class, it won't make a copy for each class inheriting it.

An event-driven approach was chosen so that each code is modulated correctly. Furthermore, it's now very easy to extend existing code and make more things happen when a room is cleared (i.e. a text book appears when room clears -> just add a listener). For example, Team 2's teleporter also enables after room cleared by listening on to the event, and until then is disabled (unless room is already cleared). The main functionality is implemented in the abstract class. Here is a flowchart representing the sequence of events:

## Flow Chart

<img width="562" height="731" alt="roomStateFlowChart" src="https://github.com/user-attachments/assets/baf062fc-4616-46da-a49b-d7ec631a3648" />
