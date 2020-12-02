# General Overview

ExamImage is the 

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

# Functions