```mermaid
graph TD
  Main.cpp --> MainWindow.cpp
	MainWindow.cpp -->|open project button| FileOperations.cpp -->|open XML project| ProjectViewController.cpp
	MainWindow.cpp -->|new project button| FileOperations.cpp -->|new project| ProjectViewController.cpp
	MainWindow.cpp -->|save project button| ProjectViewController.cpp
	MainWindow.cpp -->|insert object button| ProjectViewController.cpp
	MainWindow.cpp -->|project properties button| ProjectViewController.cpp

```