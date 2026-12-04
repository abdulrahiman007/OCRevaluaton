# OCRevaluaton

## Project Overview

This project is a prototype of an automated handwritten answer-sheet evaluation system developed using Python, Computer Vision, OCR and Natural Language Processing (NLP).

The system extracts handwritten text from PDF answer sheets, organises the extracted content by question number, compares student answers with reference answers and generates an evaluation report.

## Technologies Used

- **Python** – Main programming language
- **EasyOCR** – Handwritten text extraction
- **OpenCV** – Image preprocessing
- **PyMuPDF** – PDF page processing
- **Sentence Transformers** – Semantic similarity comparison
- **Cosine Similarity** – Comparing sentence embeddings
- **Pandas** – Data processing and report generation

## Project Workflow

1. Upload a handwritten answer sheet in PDF format.
2. Convert PDF pages into images using PyMuPDF.
3. Process images using OpenCV.
4. Extract text using the pretrained EasyOCR model.
5. Organise extracted text by question number.
6. Compare student answers with reference answers using Sentence Transformers.
7. Calculate similarity scores.
8. Assign High, Medium or Low confidence levels.
9. Flag uncertain answers for human review.
10. Generate CSV and JSON evaluation reports.

## Project Structure

```text
OCRevaluation/
│
├── answer_evaluation.ipynb
├── evaluation_report.csv
├── evaluation_report.json
├── extracted_answers.txt
├── approach_note.txt
└── README.md
```

## Installation

Install the required Python libraries:

```bash
pip install easyocr pymupdf opencv-python-headless pandas sentence-transformers
```

## Execution

1. Open `answer_evaluation.ipynb` in Google Colab.
2. Run the notebook cells in sequence.
3. Upload a handwritten answer-sheet PDF when prompted.
4. Run the OCR and evaluation pipeline.
5. View and download the generated evaluation reports.

## Output

The system generates:

- Extracted handwritten text.
- Question-wise answer organisation.
- Semantic similarity scores.
- Evaluation scores.
- Confidence classifications.
- Human-review flags.
- CSV and JSON reports.

## Limitations

- Handwriting recognition accuracy depends on image quality and handwriting style.
- Question-number detection may require manual correction.
- Semantic similarity is an approximate measure and does not guarantee answer correctness.
- Reference answers and scoring thresholds may require adjustment based on the actual marking rubric.
- Human verification is recommended for uncertain answers.

## Future Improvements

- Improve handwritten text recognition.
- Develop more reliable question segmentation across multiple pages.
- Support diagrams and mathematical expressions.
- Integrate rubric-based answer evaluation.
- Improve scoring accuracy and human-review mechanisms.

## Note

This project is an experimental prototype developed using pretrained AI models and Python libraries. It demonstrates the integration of OCR and NLP techniques for automated answer-sheet evaluation.
