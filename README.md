# Public Domain Vectors Scraper

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)](https://www.python.org/downloads/)
[![Scrapy](https://img.shields.io/badge/scrapy-2.11%2B-green)](https://scrapy.org/)

A powerful Scrapy-based web scraper for downloading and processing public domain vector graphics from [publicdomainvectors.org](https://publicdomainvectors.org). The scraper automatically downloads SVG files, optimizes them using scour, and stores metadata in MongoDB.

## Features

- 🎨 **Automated Vector Downloads**: Scrapes and downloads public domain vector graphics
- 🗜️ **SVG Optimization**: Automatically cleans and optimizes SVG files using scour
- 📊 **MongoDB Integration**: Stores metadata and prevents duplicate downloads
- 🔄 **Batch Processing**: Process existing zip files with the unzip utility
- 🛡️ **Error Handling**: Robust error handling for failed downloads and corrupted files
- ⚙️ **Configurable**: Environment-based configuration for flexible deployment
- 📁 **Category Organization**: Automatically organizes downloads by category

## Table of Contents

- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## Installation

### Prerequisites

- Python 3.8 or higher
- MongoDB instance (local or MongoDB Atlas)
- pip package manager

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/barisariburnu/python-scrapy-public-domain-vectors.git
   cd python-scrapy-public-domain-vectors
   ```

2. **Create and activate virtual environment**
   
   On Linux/Mac:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
   
   On Windows:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

## Configuration

### Environment Variables

Create a `.env` file in the project root directory based on `.env.example`:

```bash
cp .env.example .env
```

Edit the `.env` file with your configuration:

```env
# MongoDB Configuration
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/publicdomainvectors
MONGO_DATABASE=publicdomainvectors
MONGO_USERNAME=your_username
MONGO_PASSWORD=your_password

# Data Storage Configuration
DATA_PATH=./data
```

### Configuration Options

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `MONGO_URI` | Full MongoDB connection URI | - | Yes* |
| `MONGO_USERNAME` | MongoDB username | - | Yes** |
| `MONGO_PASSWORD` | MongoDB password | - | Yes** |
| `MONGO_DATABASE` | MongoDB database name | `publicdomainvectors` | No |
| `DATA_PATH` | Directory for downloaded files | `./data` | No |

\* Either `MONGO_URI` or `MONGO_USERNAME`/`MONGO_PASSWORD` must be provided  
\*\* Required if `MONGO_URI` is not set

## Usage

### Basic Scraping

Run the scraper using the main script:

```bash
python main.py
```

Or use Scrapy directly:

```bash
scrapy crawl publicdomainvectors
```

### Process Existing Zip Files

If you have already downloaded zip files and want to extract and optimize them:

```bash
python main.py unzip
```

### Cron Job Setup (Linux)

To run the scraper automatically:

1. Install and enable cron:
   ```bash
   sudo apt install cron
   sudo systemctl enable cron
   ```

2. Edit crontab:
   ```bash
   crontab -e
   ```

3. Add a cron job (example: run monthly on the 1st):
   ```bash
   0 0 1 * * cd /path/to/python-scrapy-public-domain-vectors && /path/to/venv/bin/python main.py
   ```

## Project Structure

```
python-scrapy-public-domain-vectors/
├── publicdomainvectors/
│   ├── spiders/
│   │   ├── __init__.py
│   │   └── publicdomainvectors.py    # Main spider
│   ├── __init__.py
│   ├── items.py                      # Item models and processing
│   ├── middlewares.py                # Custom middlewares
│   ├── pipelines.py                  # Data pipelines
│   ├── settings.py                   # Scrapy settings
│   └── user_agents.py                # User agent rotation
├── .env.example                      # Environment variables template
├── .gitignore                        # Git ignore rules
├── CHANGELOG.md                      # Version history
├── CONTRIBUTING.md                   # Contribution guidelines
├── LICENSE                           # GPL-3.0 License
├── main.py                           # Entry point
├── README.md                         # This file
├── requirements.txt                  # Python dependencies
└── scrapy.cfg                        # Scrapy configuration
```

## Development

### Setting Up Development Environment

1. Fork the repository
2. Clone your fork
3. Create a feature branch: `git checkout -b feature/amazing-feature`
4. Make your changes
5. Commit your changes: `git commit -m 'Add some amazing feature'`
6. Push to the branch: `git push origin feature/amazing-feature`
7. Open a Pull Request

### Code Style

This project follows PEP 8 style guidelines. Please ensure your code is properly formatted before submitting.

## Technologies Used

- **[Scrapy](https://scrapy.org/)**: Web scraping framework
- **[MongoDB](https://www.mongodb.com/)**: NoSQL database for metadata storage
- **[PyMongo](https://pymongo.readthedocs.io/)**: MongoDB driver for Python
- **[scour](https://github.com/scour-project/scour)**: SVG optimization tool
- **[svgutils](https://svgutils.readthedocs.io/)**: SVG file manipulation
- **[python-dotenv](https://github.com/theskumar/python-dotenv)**: Environment variable management

## Categories Supported

The scraper supports the following categories from publicdomainvectors.org:

- Animals
- Architecture
- Backgrounds
- Business
- Flags
- Food and Drink
- Nature
- Objects
- People
- Signs and Symbols
- Transportation

## Troubleshooting

### MongoDB Connection Issues

If you're having trouble connecting to MongoDB:
- Verify your credentials in the `.env` file
- Check if your IP address is whitelisted in MongoDB Atlas
- Ensure your MongoDB instance is running

### SVG Processing Errors

Some SVG files may fail to process due to:
- Corrupted source files
- Invalid SVG structure
- Missing dependencies

Check the console output for specific error messages.

## Contributing

Contributions are welcome! Please read our [Contributing Guidelines](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

## Author

**Barış Arıburnu**
- GitHub: [@barisariburnu](https://github.com/barisariburnu)

## Acknowledgments

- [publicdomainvectors.org](https://publicdomainvectors.org) for providing free public domain vectors
- The Scrapy community for excellent documentation and support
- All contributors who have helped improve this project

## Disclaimer

This tool is for educational purposes only. Please respect the terms of service of publicdomainvectors.org and use this scraper responsibly. Always check the website's robots.txt and terms of use before scraping.

---

⭐ If you find this project useful, please consider giving it a star on GitHub!