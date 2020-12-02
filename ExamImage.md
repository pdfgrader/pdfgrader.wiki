# General Overview

ExamImage is where you'll find most of the code for the actual viewing screen of the application. Ultimately, it is initiated and utilized within System.vala where it's packed into the main viewing pane. 

# Fields

### Variables for image rendering 

`    private bool pdfIsLoaded = false;`

    `private Poppler.Document document;`

    `private Gdk.Pixbuf pdfPagePixbufMaxScale; //the pixbuf for the pdf at max scale`

    `private Gdk.Pixbuf pdfPagePixbufCurrent; //the pixbuf that we are displaying for the current pdf page`

    `private Gtk.Image image;`

    `private int width  = 640; //arbitrary default size. this variable holds the width of pdfPagePixbufCurrent`

    `private int height = 800; //arbitrary default size. this variable holds the height of pdfPagePixbufCurrent`

    `private int defaultWidth  = 1; //the width that a pdf rendered at "%100" zoom will be. to be set in loadPDF function`

    `private int defaultHeight = 1; //the height that a pdf rendered at "%100" zoom will be. to be set in loadPDF function`

    `private double currentScale = 1.0;`

    `private const double MAXSCALE = 4.0;`

    `private double currentFocusX = 0.5; //the center x value that we are zoomed in on`

    `private double currentFocusY = 0.5; //the center y value that we are zoomed in on`

    `private int currentPage = 0;`

    `private bool isHoldingCtrl = false; //is the user currently holding the ctrl key?`

    `private bool isHoldingShft = false; //is the user currently holding the shft key?`

   
### Variables that are used when setting up a new exam project
   ` private bool is_setting_up_bounds = false;`

### Variables that represent the current bounds that the user has drawn. This is saved later when the user does a keypress.

The coordinates that users start the click on: 

    `private double coordsClickStartX;`

    `private double coordsClickStartY;`

The coordinates that users ended the click on: 

    `private double coordsClickEndX;`

    `private double coordsClickEndY;`

# Important Functions

### exit_setup() 

Represents the procedure for exiting the setup process and starts the grading process. This will update all the inputs provided during the setup process (pages per test, questions per test, question point values, the exam question set) and then save. The actual grading process is then started. Called by keypress handler for q. If/when a GUI button is added to end setup process, it will be called by that too. 

### update_bounds(double[] bounds) 

 Procedure for updating or setting the bounds on a question set. Checks whether or not there exists a question set for the currently selected grading button. If there is (user is editing bounds), add bounds to the question at that index. If there isn't (it is a new question), make a new question and throw it in there. Not to be mistaken with the QuestionSet class method set_bounds, which is called within this function.

### onKeyPressed(Gtk.Widget source, Gdk.EventKey key)

This is the main event handler for the code. You might notice that it's a ton of if statements - this is because we're seniors and we couldn't be bothered to find a better way to handle this. To add a new keypress functionality, you can map it by copy pasting some existing code provided you know the existing keyval value. 
