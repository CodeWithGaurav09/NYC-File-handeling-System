# 📂 FileForge - File Management System

FileForge is a simple file management application built with Python. It allows users to perform basic file operations such as creating, reading, updating, renaming, and deleting files. The project includes both a Command Line Interface (CLI) version and a modern web application built with Streamlit.

The main goal of this project is to understand Python file handling while creating a clean and user-friendly application.

---

## ✨ Features

- Create new text files
- Read existing file contents
- Rename files
- Append new content to a file
- Overwrite existing file content
- Delete files
- Modern Streamlit web interface
- Simple and easy-to-use design

---

## 🛠️ Technologies Used

- Python 3
- Streamlit
- pathlib
- os

---

## 📁 Project Structure

```
FileForge/
│
├── main.py          # Command Line Version
├── app.py           # Streamlit Web Application
├── fileforge_files/ # Stores created files
├── README.md
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/CodeWithGaurav09/NYC-File-handeling-System/tree/main
```

### 2. Move into the Project Folder

```bash
cd FileForge
```

### 3. Install Streamlit

```bash
pip install streamlit
```

---

## ▶️ Run the Command Line Version

```bash
python main.py
```

You will see the following menu:

```
1. Create File
2. Read File
3. Update File
4. Delete File
```

Choose the required option and follow the instructions.

---

## 🌐 Run the Web Application

```bash
streamlit run app.py
```

The Streamlit application provides an interactive interface where you can:

- Create files
- Read file contents
- Rename files
- Append text
- Overwrite files
- Delete files safely
- View all files available in the workspace

---

## 📚 What I Learned

While building this project, I practiced:

- Python File Handling
- Exception Handling
- Working with `pathlib`
- Reading and Writing Files
- File Renaming and Deletion
- Building Interactive Applications using Streamlit
- Creating a clean user interface

---

## 🔮 Future Improvements

- Search files by name
- Download files
- Upload existing files
- File encryption
- User authentication
- Dark and Light theme switch
- File size and creation date information

---

## 📸 Preview

The Streamlit version offers a clean interface for managing files with separate sections for Create, Read, Update, and Delete operations.

---

## 🤝 Contributions

Suggestions and improvements are always welcome. Feel free to fork this repository and submit a pull request.

---

## 📄 License

This project is created for learning purposes and is free to use.
