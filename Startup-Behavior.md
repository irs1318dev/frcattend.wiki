## Related Python Modules
* irsattend.__main__
* irsattend.model.config
* irsattend.view.main

## Starting IRSAttend Application
1. If not already done, run `uv sync` in the root repo folder to build the virtual environment.
2. Activate the virtual environment by running `.venv/Scripts/activate` (Windows) or `source .venv/bin/activate` (other OSs) from the root repo folder.
3. Run `attend` to run the attendance program. This works because of the [project.scripts] section in the pyproject.toml file.

## Specifying Database and Configuration File Locations
We've added two optional arguments to IRSAttend:
* Add `-d <database-path>` to specify the location of the Sqlite database. Can also use `--db-path`.
* Add `-c <config-file-path>` to specify the location of the TOML config file. Can also use `--config-path`.

for example:
```bash
attend -d attend2025.db -c configs/config2025.toml
# IRSAttend will use the attend2025.db database file and a configuration file in the configs subfolder.
```

## Startup Behavior
### Database File
* If the `-d` argument is NOT specified, the app looks for a database file named *irsattend.db* in the current folder. If no database file is found, the user will need to select a database file on IrsAttend's main screen (main screen will show database as None).
* If the `-d` argument IS specified, *irsattend.db* attempts to open the file specified after the `-d` argument.

### Config File
* If the `-c` argument is NOT specified, the app looks for a TOML file named *irsattend.toml* in the current folder. If no file is found, the app uses default config settings, most of which are `None`.
* If the `-c` argument IS specified, *irsattend.toml* attempts to open the file specified after the `-c` argument and load its settings.

### Show Main Screen.
IRSAttend will request that the user enter a password then show the main screen when it first starts up. See [[Screens | Screens]].

## Example Config File
Default name is irsattend.toml
```toml
qr_code_dir = "qr_codes"
password_hast = "095eaa09cd36d1f1e7a963c9ad618edab13f466882c9027ab81ffc18b0eb727e"
camera_number = 0
smtp_server = "server"
smtp_port = 465
smtp_username = "noreply@team1318.org"
smtp_password = "
smtp_password = "1318"
email_sender_name = "IRS Attendance System"
```