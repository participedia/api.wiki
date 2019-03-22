Our old localization was something like:

1. Keep a list of localization key/value string pairs under source control in configuration-file format. Can only be accessed as a list, no other structures.
2. Only programmers can change this list, which was unordered, long, and hard to detect repetition in (a potential source of errors).
3. After every change the file would have a script run to convert from configuration format to JSON for easier use. Forgetting this was another potential source of errors.
4. Both formats were checked into source control. Edits to the JSON directly would be overwritten the next time the configuration file was processed (another potential source of errors).
5. Localized values not available to the backend search engine without involving the front end code.
6. Not editable without using version control (i.e., only developers could update)

Goal for localization:

1. Keep each set of localization keys in JSON format in a convenient format: mostly still a big list but we can add substructure for i.e. legal values for a field. Keep the JSON file in the database as JSON. Having structure for the file is a convenience, but a nice one.
2. Using JSON directly also prevents repetitions and errors from keeping data in two formats.
3. Expose this file through a simple template for admin-level editing. Anyone with admin access can make spelling corrections or minor tweaks. Adding or removing fields still requires developers to make changes in source control, and should continue to because changes at that level have other knock-on effects. 
4. By keeping templates simple (mostly just iterating a list) we can auto-generate them keeping them easy to develop and maintain with no additional dependencies to keep up with.
5. Adding a new localization can similarly use auto-generated forms, with values in the source language (English for now) and the destination language side by side.
5. By keeping localization in the backend we can localize strings in the search engine.
6. Keep a canonical list of keys that is not admin-editable and is used to validate the JSON files to make sure we are not adding or deleting keys accidentally. 

Current state:

1. Some localization strings are in SQL tables and assembled into JSON structures on the fly. This has been a super pain in the ass to work with and was a result of me both overthinking the problem and underthinking the use cases. Storing JSON directly will be much easier and faster and can be a matter of generating JSON from the SQL as we do now, but saving the results in a JSON value in the database and using that instead of the table/rows version. This takes advantage of PostgreSQL's adaptability (it can be used as SQL tables or as key/value document store).
2. Other localization strings are in JSON files in the file system and read in at startup. This is fine until we get the editing interface done, but we'll want to move them into the database so admins can edit them. This is relatively trivial once we have the JSON files.