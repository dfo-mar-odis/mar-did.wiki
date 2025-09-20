# Data Submission Standalone Application

## Overview

The Data Submission Standalone Application is designed to facilitate the bulk upload of numerous files collected by OESD or CESD teams during sea missions to the Mar-did Django application. This application addresses the limitations of web browser uploads when dealing with hundreds of files.

## Architecture

The standalone application will follow a modular architecture with these key components:

1. **Core Upload Engine** - Manages authentication, file transfers, and API communication
2. **File Type Modules** - Plugins for handling different data file formats
3. **Configuration Manager** - Handles connection settings and user preferences
4. **File Organization System** - Structures files according to Mar-did requirements

## Technical Design

```python
# Core structure of the application
project_structure = {
    "mar_did_uploader/": {
        "__init__.py": "",
        "core/": {
            "__init__.py": "",
            "auth.py": "# Authentication with Mar-did API",
            "uploader.py": "# Core upload functionality",
            "config.py": "# Configuration management"
        },
        "modules/": {
            "__init__.py": "",
            "base_module.py": "# Abstract base class for file type modules",
            "ctd_module.py": "# CTD data file handling",
            "imagery_module.py": "# Image file handling"
        },
        "ui/": {
            "__init__.py": "",
            "main_window.py": "# Main application interface",
            "progress_view.py": "# Upload progress visualization"
        },
        "utils/": {
            "__init__.py": "",
            "file_organizer.py": "# Organizes files per Mar-did requirements",
            "validators.py": "# File validation functions"
        },
        "main.py": "# Application entry point"
    }
}
```

## Workflow

1. **Selection**: User selects a directory containing files to upload
2. **Validation**: Application validates files and organizes them by type
3. **Authentication**: User authenticates with Mar-did credentials
4. **Processing**: Files are processed by appropriate modules (data extraction/transformation)
5. **Organization**: Files are organized according to Mar-did directory structure
6. **Upload**: Files are uploaded to the server via REST API
7. **Verification**: Application verifies successful upload and provides a summary

## Modular Extension

New file types can be supported by creating modules that inherit from the base module:

```python
from abc import ABC, abstractmethod

class BaseFileModule(ABC):
    """Base class for file type modules"""
    
    @abstractmethod
    def validate(self, file_path):
        """Validate if file matches this module's type"""
        pass
        
    @abstractmethod
    def process(self, file_path):
        """Process the file before upload"""
        pass
        
    @abstractmethod
    def get_target_path(self, file_path):
        """Determine the target path in media directory"""
        pass
```

## Integration with Mar-did

The application will use the Mar-did API to:
1. Authenticate users
2. Submit metadata about uploads
3. Transfer files to appropriate locations in the media/ directory
4. Verify upload integrity

## Installation and Setup

The application will be distributed as a standalone executable for Windows/Mac/Linux with a simple configuration file for specifying:
- Mar-did server URL
- Default upload preferences
- Module-specific settings

## Future Considerations

- Resumable uploads for network interruptions
- Batch scheduling for large uploads
- Pre-upload validation against data standards
- Local caching of upload history