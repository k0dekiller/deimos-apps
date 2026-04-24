# Publishing your app
To publish an app, you must first meet a few requirements:
- It should contain documentation either in the `README.md` file, in that repo's GitHub Wiki, or as a link to another website that provides it.
- It should provide some feedback that the app has launched correctly.
- It shouldn't help people cheat in exams.
- It should be cross-compatible across official Deimos ports, unless it requires a specific type of hardware to work.
- It should work on both Raspberry Pi Pico and Raspberry Pi Pico W unless it requires WiFi functionality to work.
- It shouldn't touch the OS or other apps in any way without user approval. **OS and app patchers should insert a disclaimer on app start**.
- It shouldn't directly harm the hardware in any way without user approval.

Once you meet all of these rules you can finally make a pull request that adds a line to `index.txt` that contains `<user>/<repo> <app_name>`, where `user` is the repository owner, `repo` is the repository name and `app_name` is the name you gave to the app's source code file **stripped of its extension** (will default to `main` if not specified).

# Reporting apps
If you found an app that breaks one or more of the above rules, please create a pull request that removes it from `index.txt` and describes what rules it's breaking. If it's actually breaking the rules, the pull request will be accepted, otherwise it will be rejected.
