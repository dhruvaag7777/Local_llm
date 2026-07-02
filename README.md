# Local LLM

A local language model application with CLI and web interface support.

## Overview

This project provides a local implementation of a Large Language Model (LLM) with both command-line and web application interfaces. It uses Chroma DB for vector storage and management.

## Features

- **Local LLM Processing** - Run language model inference locally
- **CLI Interface** - Command-line interface for direct interaction
- **Web Application** - Streamlit-based web interface via `app.py`
- **Vector Database** - Chroma DB integration for efficient data management
- **Data Management** - Organize and process data locally

## Project Structure

```
Local_llm/
├── app.py                              # Main Streamlit web application
├── cli.py                              # Command-line interface
├── requirements.txt                    # Python dependencies
├── start.bat                           # Windows batch starter script
├── start_fixed.bat                     # Fixed Windows batch starter
├── chroma_db/                          # Chroma database directory
├── data/                               # Data storage directory
└── README.md                           # This file
```

## Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Setup

1. Clone the repository:
```bash
git clone https://github.com/dhruvaag7777/Local_llm.git
cd Local_llm
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### Web Application

Run the Streamlit web interface:

```bash
streamlit run app.py
```

The application will open in your default browser at `http://localhost:8501`

### Command-Line Interface

Run the CLI:

```bash
python cli.py
```

### Windows Quick Start

On Windows, you can use the provided batch scripts:

- **start_fixed.bat** - Recommended for starting the application
- **start.bat** - Alternative starter script

## Dependencies

See `requirements.txt` for a complete list of dependencies. Key packages typically include:
- Streamlit (for web interface)
- Chroma (for vector database)
- Additional LLM-related libraries

## Directory Structure

- **chroma_db/** - Chroma vector database storage
- **data/** - Data files and documents for processing

## Contributing

Feel free to fork this repository and submit pull requests for any improvements.

## License

This project is open source and available under the MIT License (unless otherwise specified).

## Author

**dhruvaag7777**

## Support

If you encounter any issues, please open an issue on the GitHub repository.
