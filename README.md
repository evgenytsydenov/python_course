# Grading system for Python course

This is a system for assigning and automatically grading Jupyter notebooks.
Communication between students and the grading system is implemented via email.
Assignments are released to students via
[Google Drive](https://www.google.com/intl/en-GB/drive/).

How it works:

1. The teacher sets up the course backend: downloads the source code, adds
   lessons, and publishes them for students.
   ![Adding lessons image](demo/adding_lessons.png "Adding lessons image")
2. The student downloads an assignment from the Google Drive folder, solves it,
   composes an email message with the solution files attached, and sends it to
   the teacher.
   ![Sending submissions image](demo/sending_submissions.png "Sending submissions image")
3. The grading system parses email messages, grades them with tests prepared by
   the teacher (hidden from students).
4. If the submission is valid, a feedback message with grades is sent to the
   student.
   ![Feedback message image](demo/feedback_message.png "Feedback message image")

   If something is wrong with the submission, an error message is sent to the
   student.
   ![Unknown lesson message image](demo/unknown_user_message.png "Unknown lesson message image")

## How to set up a course

### Step 1: Download source code

First, download the source code and rename the `.env.template` file to `.env`.
The steps below explain how to set the environment variables in this file.

### Step 2: Specify course details

Set the `COURSE_NAME` variable to the name of the course (for example, "Python
course").

The value of `TEACHER_EMAIL` is used in feedback messages and as the recipient
of service messages, which are sent when the grading system fails.

### Step 3: Prepare exchanger

The exchanger is responsible for fetching new submissions and sending feedback
after grading. This implementation uses email communication via the Gmail API.

To set it up:

1. Create a project [on Google Cloud](https://cloud.google.com/).
2. Enable the Gmail API, create an OAuth client account for desktop applications,
   and download its keys in JSON format.
   See the [Gmail API docs](https://developers.google.com/gmail/api/quickstart/python)
   for details.
3. Insert the keys as a JSON string in the `.env` file under the `GMAIL_CREDS`
   variable.
4. Set `GMAIL_FETCH_LABEL` (for example, `"Python course for masters"`). Each
   message with this label will be considered a submission.
5. Set `GMAIL_FETCH_KEYWORD` and `GMAIL_FETCH_ALIAS`. They are used to create a
   Gmail filter automatically when the grading system starts. All messages that
   are addressed to `GMAIL_FETCH_ALIAS` and contain `GMAIL_FETCH_KEYWORD` in the
   subject will be marked with `GMAIL_FETCH_LABEL`.
6. Set `GMAIL_SEND_NAME` and `GMAIL_SEND_EMAIL` to specify the "from" part
   of outgoing messages.

### Step 4: Prepare database

The grading system uses a database. It can be [MySQL](https://www.mysql.com/),
[PostgreSQL](https://www.postgresql.org/), or any other database that is
supported by [SQLAlchemy](https://www.sqlalchemy.org/).

You must set `DB_DRIVER`, `DB_HOST`, and `DB_PORT` for the database connection.
The `DB_NAME` database stores the course data, and the user defined
by `DB_GRADER_USER` and `DB_GRADER_PASSWORD` must have superuser permissions for
it. `DB_ROOT_PASSWORD` is used only when the database is created in a Docker
container.

The `DB_NAME` database must be created beforehand. However, all the necessary
tables will be created and populated automatically.

### Step 5: Specify service parameters

When the grading system fails, a service email with the exception traceback is
sent to `TEACHER_EMAIL` via an SMTP server. To connect to the server,
set `SERVICE_EMAIL_SERVER`, `SERVICE_EMAIL_PORT`, `SERVICE_EMAIL_LOGIN`,
and `SERVICE_EMAIL_PASSWORD`.

### Step 6: Install dependencies

All the necessary dependencies are listed in `requirements.txt`. Install
Python 3.9 on your system, create a virtual environment, and install packages as
usual:

```shell
pip install -r requirements.txt
```

To enable the necessary extensions in Jupyter, run this in the terminal:

```shell
jupyter nbextension install --sys-prefix --py nbgrader --overwrite
jupyter nbextension enable --sys-prefix --py nbgrader
jupyter serverextension enable --sys-prefix --py nbgrader
```

### Step 7: Add lessons

The grading system uses
[nbgrader](https://github.com/jupyter/nbgrader/tree/8a498b320b8a91f83edaa1ab9aa5c280c976c572)
under the hood. Details on creating assignments, the folder structure, and the
content of the `nbgrader_config.py` file can be found
[in its docs](https://nbgrader.readthedocs.io/en/stable/).

To add an assignment, launch Jupyter from the project root, go to
the `Formgrader` page, and click on `Add new assignment`. You can also use
the `scripts/add_lesson.py` script to do the same: specify the lesson name at
the end of the script before running it.

Open the assignment source folder, add a notebook and any necessary files. Note
that the name of the notebook must match the assignment name.

The notebook should contain tasks for students. Each task must consist of the
following cells:

1. One read-only Markdown cell with a heading in the
   format `#### TODO: <Task name>`. These task names will be automatically
   parsed for feedback messages. The pattern of task names can be changed
   in `definitions.py`.
2. One or several cells with `### BEGIN SOLUTION` and `### END SOLUTION`
   comments where the solution should be written. Mark these cells
   as `Autograded answer`.
   See the [nbgrader docs](https://nbgrader.readthedocs.io/en/stable/user_guide/creating_and_grading_assignments.html)
   for more details.
3. One cell with `### BEGIN HIDDEN TESTS` and `### END HIDDEN TESTS` comments
   for tests. Mark these cells as `Autograded tests`.
   See the [nbgrader docs](https://nbgrader.readthedocs.io/en/stable/user_guide/creating_and_grading_assignments.html)
   for more details. Specify the max score for each test cell. The total score
   of the assignment should be equal to 100.

A lesson template can be found [here](demo/lesson.ipynb).

After the lesson content is prepared, click `Generate` on the `Formgrader` page
of Jupyter to create a release version of the lesson. Now, you can see how your
assignment will look to students.

### Step 8: Add users

To add a user, launch Jupyter from the project root, go to `Formgrader`, then
to `Manage Students`, and click on `Add new student`. Next, fill in all the
fields: `Student ID`, `First name`, `Last name`, and `Email`.
The `Student ID` and `Email` must be unique and non-empty.

You can also use the `scripts/add_user.py` script, which automatically creates
student IDs, validates emails, and makes other necessary checks. Specify the
user details at the end of the script before running it.

### Step 9: Publish lessons

When you are ready to send assignments to students, specify the lesson
names in the `scripts/publish_lesson.py` script and run it. This will generate
student versions of the lessons and upload them to Google Drive.

Before this, you must complete some preparations:

1. Enable the Google Drive API for your project created
   at [Step 3](#step-3-prepare-exchanger), create a service account, and
   download its keys in JSON format.
   See the [Google Drive API docs](https://developers.google.com/drive/api/v3/quickstart/python)
   for details.
2. Insert the keys as a JSON string in the `.env` file under `GDRIVE_CREDS`.
   Copy the email of the service account.
3. Create a folder in your Google Drive to store the public versions of
   assignments, and set `GDRIVE_PUBLISH_FOLDER` to its name. Share this folder
   with the email from the previous step and grant it "editor" permissions.

Now you can run the `scripts/publish_lesson.py` script. It will create all the
necessary folders in your Google Drive folder, share them via links, and upload
the files. Local release versions are also synchronized automatically when the
grading system starts.

Do not modify cloud release folders on your own. If you want to change
something, do it locally and run the publishing script again. The shared folders
and their links will stay the same, but their content will be updated.

### Step 10: Start grading

To start the grading process, run `main.py` from the project root.

Students should download assignments from the Google Drive release folder,
insert their solutions, and send the files as attachments
to `GMAIL_FETCH_ALIAS`. The subject of each message must have the
format "`GMAIL_FETCH_KEYWORD` / `lesson name`". The feedback will be sent to the
student within several minutes.

The progress of students can be found on the `Formgrader` page of Jupyter.
