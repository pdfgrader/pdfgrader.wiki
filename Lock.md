# General Overview

This is a general lock class to prevent issues with concurrent grading. As of now, true concurrency in grading across network isn't really supported or encouraged - this is a feature that should be implemented in the future though. 

# Fields

`private static int current_question_number`

# Important Functions

### release_lock

Releases the lock - uses Glib. As a contributor to 2.0, I've only ever had to use this once. 