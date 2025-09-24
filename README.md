# Internet Download Manager

A Java-based download manager application that provides a graphical interface for downloading files from the internet with features like progress tracking, pause/resume functionality, and multi-protocol support.

## Features

- **Multi-Protocol Support**: Download files via HTTP and FTP protocols
- **Progress Tracking**: Real-time download progress with visual progress bars
- **Pause/Resume**: Ability to pause and resume downloads
- **Download Queue**: Manage multiple downloads simultaneously
- **File Management**: Organize and track downloaded files
- **User-Friendly GUI**: Intuitive Swing-based graphical interface
- **Download History**: Keep track of completed and failed downloads

## System Requirements

- Java 8 or higher
- Windows/Linux/macOS
- Internet connection

## Project Structure

```
src/filesdownloader/
├── DownloadManagerGUI.java    # Main GUI application
├── DownloadManager.java       # Core download management logic
├── Downloader.java           # Base downloader interface
├── HttpDownloader.java       # HTTP protocol implementation
├── FTP_Download.java         # FTP protocol implementation
├── DownloadTableModel.java   # Table model for download list
├── ProgressRenderer.java     # Progress bar renderer
├── Add_Download.java         # Dialog for adding new downloads
├── Splashscreen.java         # Application splash screen
├── Aboutframe.java          # About dialog
└── Helpframe.java           # Help documentation frame
```

## How to Run

1. **Compile the project:**
   ```bash
   javac -d build src/filesdownloader/*.java
   ```

2. **Run the application:**
   ```bash
   java -cp build filesdownloader.DownloadManagerGUI
   ```

3. **Or use an IDE:**
   - Open the project in NetBeans, Eclipse, or IntelliJ IDEA
   - Run the `DownloadManagerGUI.java` file

## Usage

1. Launch the application
2. Click "Add Download" to add a new file URL
3. Enter the download URL and specify the destination folder
4. Monitor download progress in the main window
5. Use pause/resume controls as needed
6. View completed downloads in the download history

## Supported File Types

The application can download any file type including:
- Documents (PDF, DOC, TXT)
- Images (JPG, PNG, GIF)
- Videos (MP4, AVI, MKV)
- Archives (ZIP, RAR, TAR)
- Software packages (EXE, MSI, DEB)
- Any other file format

## Technical Details

- **Language**: Java
- **GUI Framework**: Swing
- **Architecture**: Observer pattern for download progress updates
- **Threading**: Multi-threaded download implementation
- **Protocols**: HTTP/HTTPS and FTP support

## License

This project is available for educational and personal use.

## Author

Developed by Salma