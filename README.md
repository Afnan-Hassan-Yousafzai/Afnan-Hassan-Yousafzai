# Afnan Hassan

**Cybersecurity & AI/ML Engineering** · Abbottabad, Pakistan

I build local AI tools and explore how software handles access to code, files and networks. I study Software Engineering at COMSATS University Islamabad, Abbottabad Campus.

Two questions shape my work. How much of a codebase should an AI assistant see? What can a filesystem tell us about suspicious activity when a busy editor can trigger the same alert?

[LinkedIn](https://www.linkedin.com/in/afnan-hassan-yousafzai/) · [Email](mailto:afnanhassan2k5@gmail.com) · [All repositories](https://github.com/Afnan-Hassan-Yousafzai?tab=repositories)

## Selected work

### [Synapse](https://github.com/Afnan-Hassan-Yousafzai/SideKick--Local-Copilot) · Local AI for VS Code

I built Synapse independently. It connects to Ollama on localhost by default, streams chat replies and suggests fixes for diagnostics. I limited the code included in workspace reviews and added a confirmation prompt before Synapse creates or replaces a named file.

**TypeScript · VS Code API · Ollama**  
[Data flow](https://github.com/Afnan-Hassan-Yousafzai/SideKick--Local-Copilot#where-your-code-goes) · [Streaming parser](https://github.com/Afnan-Hassan-Yousafzai/SideKick--Local-Copilot/blob/main/src/chat.ts) · [Edit safeguards](https://github.com/Afnan-Hassan-Yousafzai/SideKick--Local-Copilot/blob/main/src/policy.ts) · [Tests](https://github.com/Afnan-Hassan-Yousafzai/SideKick--Local-Copilot/tree/main/tests)

### [PULSE FS](https://github.com/Afnan-Hassan-Yousafzai/FUSE-UserSpace-File-System) · Filesystem security

I built a userspace filesystem prototype that encrypts file contents. Its dashboard shows mount activity, vault status and bursts of writes. I documented how ordinary saves can trigger an alert and which metadata remains visible after encryption.

**Python · FUSE · PyQt6 · AES-GCM**  
[Design limits](https://github.com/Afnan-Hassan-Yousafzai/FUSE-UserSpace-File-System#limits-worth-testing) · [Filesystem callbacks](https://github.com/Afnan-Hassan-Yousafzai/FUSE-UserSpace-File-System/blob/main/src/crypt_fs.py)

### [Vellum](https://github.com/Afnan-Hassan-Yousafzai/Vellum) · Local network messaging

**First place, 2025 Computer Networks Competition** · Backend lead and socket programmer

I wrote the Java socket layer for our team's messaging app. Clients discover the server over UDP, then use separate TCP connections for chat and file transfers so a large file doesn't have to share the message stream.

**Java · TCP/UDP · JavaFX · MySQL**  
[Server code](https://github.com/Afnan-Hassan-Yousafzai/Vellum/blob/Vellum/src/Network/Server.java) · [Team and results](https://github.com/Afnan-Hassan-Yousafzai/Vellum#readme)

### [OMR Lab](https://github.com/Afnan-Hassan-Yousafzai/AI-Assignment-and-Project-Group) · Computer vision for paper quizzes

Our team connected a Flutter scanner to a Python grading service. It reads QR answer keys, identifies marked bubbles on 16- and 40-question sheets and returns an annotated image so teachers can review the result.

**Flutter · FastAPI · OpenCV · EasyOCR**  
[Sample sheets](https://github.com/Afnan-Hassan-Yousafzai/AI-Assignment-and-Project-Group/tree/main/sample) · [Grading code](https://github.com/Afnan-Hassan-Yousafzai/AI-Assignment-and-Project-Group/blob/main/src/omr-server-files/main.py)

## Background

- **Zippy Ecom Solutions** · Flutter Developer Intern, January–March 2026. I built responsive mobile screens in Dart and worked with senior developers to fix bugs.
- **COMSATS Abbottabad** · Campus Honor Roll for a 4.0/4.0 semester GPA in Software Engineering.

## More projects

| Project | What I explored |
| --- | --- |
| [FANI JARVIS](https://github.com/Afnan-Hassan-Yousafzai/FANI-JARVIS) | Connecting voice input, local inference and a Python plugin registry |
| [Local Notes](https://github.com/Afnan-Hassan-Yousafzai/Notes-App) | Persisting editable objects on a device with Flutter and Hive |
| [Task List](https://github.com/Afnan-Hassan-Yousafzai/To-Do-List-Application) | Keeping interactive list state consistent across restarts |

## Contact

I'm interested in cybersecurity and AI/ML engineering roles, especially application security, local AI and developer tools. Reach me on [LinkedIn](https://www.linkedin.com/in/afnan-hassan-yousafzai/) or [by email](mailto:afnanhassan2k5@gmail.com).
