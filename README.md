# NLP Mini Project - PDF Translation

## Team Members
- Saloni Gaonkar (9897)
- Shreya Ghorpade (9898)
- Shreya Joshi (9905)
- Fiza Khan (9907)

## Description
A comprehensive PDF translation application that translates documents between English and Hindi while preserving the original document formatting, layout, and visual structure. The application uses advanced OCR technology, text extraction, and overlay rendering to maintain document integrity during translation.

## Features
- **Bidirectional Translation**: Supports English ↔ Hindi translation with auto-detection
- **Layout Preservation**: Maintains original document formatting, fonts, and positioning
- **Multiple Translation Modes**: 
  - Span-level (word-by-word)
  - Line-level (sentence-by-sentence)
  - Block-level (paragraph-by-paragraph)
  - Hybrid mode (intelligent text segmentation)
  - Overlay mode (custom positioning)
- **OCR Integration**: Built-in OCR support for scanned documents
- **Font Support**: Includes Devanagari fonts for proper Hindi text rendering
- **Annotation System**: Automatic highlighting and annotation generation
- **Web Interface**: User-friendly Streamlit-based GUI

## Technology Stack
- **Frontend**: Streamlit
- **PDF Processing**: PyMuPDF (fitz)
- **OCR**: OCRmyPDF
- **Translation**: Google Translate API
- **Image Processing**: Pillow
- **Font Rendering**: Custom Devanagari font support

## Installation

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Setup Instructions

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd "NLP MIni Project"
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**:
   ```bash
   streamlit run app.py
   ```

4. **Access the application**:
   - Open your web browser
   - Navigate to `http://localhost:8501`

## Usage

1. **Upload PDF**: Click "Browse files" and select your PDF document
2. **Configure Settings** (optional):
   - Choose translation mode (span/line/block/hybrid/overlay/all)
   - Set translation direction (en→hi, hi→en, or auto)
   - Adjust OCR and font settings
3. **Run Translation**: Click "Run translation" button
4. **Download Results**: Download the translated PDF(s) as a ZIP file

## Project Structure
```
NLP MIni Project/
├── PDF_Translate/          # Core translation modules
│   ├── pipeline.py         # Main translation pipeline
│   ├── textlayer.py        # Text extraction and processing
│   ├── ocr.py             # OCR functionality
│   ├── overlay.py         # Overlay rendering
│   ├── hybrid.py          # Hybrid translation mode
│   └── utils.py           # Utility functions
├── assets/fonts/          # Devanagari and English fonts
├── app.py                 # Streamlit web application
├── requirements.txt       # Python dependencies
└── README.md             # Project documentation
```

## Translation Modes

- **Span Mode**: Translates individual words while preserving exact positioning
- **Line Mode**: Translates complete sentences for better context
- **Block Mode**: Translates entire paragraphs for maximum context
- **Hybrid Mode**: Intelligently segments text based on layout structure
- **Overlay Mode**: Uses pre-defined positioning for custom layouts
- **All Mode**: Generates results using all methods for comparison

## Troubleshooting

- **OCR Issues**: Ensure the PDF has clear, readable text
- **Font Problems**: Check that Devanagari fonts are properly installed
- **Translation Errors**: Verify internet connection for Google Translate API
- **Memory Issues**: Try processing smaller PDF files or reduce DPI settings