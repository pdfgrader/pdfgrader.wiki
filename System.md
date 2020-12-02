# General Overview

Along with ExamImage, this is the main 'meat' of the pdfgrader program. This contains most of the primary functionality and serves as the entry point to the program. 


# Fields

    public static unowned Gtk.Window? mainWindow;

    public static Gtk.EventBox examEventBox;

    public static ExamImage examImage;

    public static Gee.ArrayList<QuestionSet> examQuestionSet; //the master list of all QuestionSets for the current exam

    public static int examPagesPerTest = 0;

    public static int examQuestionsPerTest = 0;

    public static int question_incrementer = 0; 

    public static string password = "garbage";

    public static string PDFPath;
    
    public static Gtk.Menu menuQuestion; //the question menu that we need to add to once we know how many questions there are.

    public static int currentQuestion = -1; //which question is the grader currently viewing/grading?

    public static int currentTest = 0; //which exam number is the grader currently working on?

    public static bool isGrading = false; //have we finished setup/are we currently focusing on a particular question?

    public static Gtk.ProgressBar progress_bar; //progress bar for user to view how many questions are graded out of total number of questions

    public static Gtk.Grid marksGrid; //the grid that shows all of the current questions marks

    public static Gtk.ActionBar page_nums; //Entry box for the value of examPagesPerTest on setup

    public static bool isBindingNewMarkHotkey = false;

    public static MarkViewHotkeyButton markHotkeyButton;

    public static Gtk.RadioButton name_radio; //Radio button with name, needs to be global so other radio buttons can be added to the set of radio buttons

    public static int active_grading_button = 0; //The question number of the radio button that is currently selected. 0 means name is selected

    public static Gtk.Label notification_label; //Notification label at the bottom of the marksGrid - updates when changes are made during setup

# Important Functions

### initUI() 

This is where all the code pertaining to UI and window setup is. Currently, everything in the application is comprised of various panes. You can only split panes horizontally or vertically as far as we know, so as a result everything will end up being nested inherently. Fortunately, the code inside this function is relatively easy to parse. Once you understand that panes have to be initiated and widgets need to be packed into the panes, it's fairly straightforward from there. Valadocs has great documentation for this. 

# Developer Notes/Tips/FAQ

### Yes, this file is 1000 lines long
It used to be over 1700. We did our best with decoupling, but there is always room for further improvement. Unfortunately due to the nature of this file, it will end up being long regardless of how much you decouple, especially as we add more features in the future. 

### Where do I find UI code

The initUI() function has everything you need. Vala has surprisingly competent documentation for widgets - the only problem was that a lot of the widgets used in the early 1.0 version is now legacy and no longer supported. You may have to get creative with workarounds, but for the most part, the widgets on the valadocs are still supported and you'll be able to use calls to pack() to pack them into the various panes. 
