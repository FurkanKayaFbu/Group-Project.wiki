# C++ Implementation (CRUD Operations)

Implemented the DatabaseManager class with the following core functions:

    Create (insertStudent)

        Uses parameterized queries (w.quote()) to sanitize input and prevent SQL injection.

        Commits transactions securely using pqxx::work.

    Read (readStudents)

        Retrieves all records using SELECT query.

        Parses the pqxx::result object to display student details in the terminal.

    Update (updateStudent)

        Modifies specific fields (Name, Dept, Email) based on the unique id.

        Includes error handling to warn if a non-existent ID is targeted.

    Delete (deleteStudent)

        Permanently removes a record based on the unique id.