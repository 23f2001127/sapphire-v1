# Sapphire v1

A prototype that turns a photo of an electricity or diesel bill into a carbon footprint report for small businesses.

## How it works

1. Upload an image of a bill.
2. Tesseract OCR reads the text and finds the units consumed.
3. The app multiplies the units by an emission factor to get kg CO2e.
4. You download the result as a PDF report.

| Source | Factor used (kg CO2e per unit) |
| --- | --- |
| Electricity (kWh) | 0.82 |
| Diesel (litre) | 2.68 |

## Run it locally

Install [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) first. The path in `processor.py` is the Windows default; change `tesseract_cmd` if yours is elsewhere.

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000. There is a sample bill in `uploads/WebBill.JPG`.

## Limitations

- Units are found by simple text matching, so unusual bill layouts can be misread. Check the result.
- Anything that doesn't mention diesel is treated as electricity.
- Reports are estimates, not certified audits.

## License

[MIT](LICENSE)
