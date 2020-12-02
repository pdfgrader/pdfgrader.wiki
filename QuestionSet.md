# General Overview

This QuestionSet object is the set of all questions in a test. This is a broad overview of each question on a test and will contain information such as the total number of points possible, what page it's on, etc. 


# Fields 

public int question_num; // question number

public double total_points; // total points possible

public double[] bounds;

public int page_num; // which page is this question on?

public Gee.HashMap<int, Mark> rubric_pool;

public Gee.ArrayList<Question> questions;

# Important Functions to note 

### init_question_set(int num) 

Fills question set with new empty questions. This one has to be called before grading starts but can only be called after the number of tests has been determined (this should be at the very end of the startup function unless that has changed since time of writing). 
