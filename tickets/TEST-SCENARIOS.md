# Test Scenarios

Go through each step in the app and tick the box if the result is as expected. Otherwise write down what happened, ideally with a screenshot.

**App address:** https://192.168.30.10

**You need:** a customer with a working template, a normal invoice PDF, an invoice with freight and a discount, and a file that is not a PDF.

---

## A. Login

**A1 – Login**
1. Log in. → Template Manager opens.
2. Log out. → You are logged out.

**A2 – Without login**
1. Use upload, review and download without logging in. → It works.

---

## B. Customers and templates

**B1 – Customers**
1. Create a customer. → It is in the list.
2. Select the customer. → Its templates are shown.

**B2 – Create a template**
1. Create a template for a customer. → Status is Draft.
2. Upload a sample PDF. → Text areas are shown on the PDF.
3. Click an area or draw one, and link it to a field. → Link is saved.
4. Define the table area. → Rows are recognized.
5. Check the field list. → Each field shows required or optional.
6. Save. → Status is Ready.

**B3 – Use a saved template**
1. Save a new or edited template. → You can use it right away.

**B4 – Edit and delete**
1. Change a template and leave without saving. → Change is not kept.
2. Change it again and save. → Change is kept.
3. Delete a template. → Warning appears, you must confirm.
4. Confirm. → Template is gone.

---

## C. Upload and extraction

**C1 – Upload**
1. Add PDFs by drag and drop and with the file picker. → All are listed with name, size and status.
2. Add the file that is not a PDF. → It shows as failed.
3. Remove one file. → Only that file is removed.

**C2 – Extraction**
1. Choose customer and template, upload PDFs, start extraction. → Results appear.
2. Compare the results with the PDF. → They match.
3. Switch between files. → Each file shows its own results.

---

## D. Review

**D1 – Review screen**
1. Open the review. → Data is shown next to the PDF.
2. Look at the values. → Each shows OK, Missing or Invalid.
3. Fix a value. → Status and error count update immediately.
4. Check the summary. → It shows the errors and if the file is ready.

**D2 – Tariff numbers**
1. Check a 6-digit and an 8-digit tariff number. → 6 digits become 8, 8 digits stay the same.

**D3 – Preference**
1. In a template, set where the marker is and which marker means preference. → It is saved.
2. Extract an invoice. → Items with the marker show 300, all others show 100.
3. Use an invoice with an unclear value (e.g. DIV, unknown). → Warning with the original value.
4. Set 100 or 300 by hand. → Warning disappears.

**D4 – Currency**
1. Extract an invoice. → One currency is shown for the invoice.
2. Try to download before confirming it. → Not possible.
3. Confirm or correct it. → Download is possible.
4. Use a template without currency. → Warning, you choose the currency.

**D5 – Procedure code**
1. Open the selection. → 4000 and 4200, nothing preselected.
2. Select one for each of two files. → Each file keeps its own code.

**D6 – Discount and freight**
1. Enter freight. → It is spread over the items by weight.
2. Enter a discount as amount or percentage. → It is spread over the items by value.
3. Check the preview. → Discount, freight and net value per item are shown.
4. Change a value, the freight or the discount. → Everything updates immediately.
5. Check an item without weight. → It gets no freight, a warning shows the amount not spread, download still works.
6. Enter its weight. → Freight is spread.
7. Compare with your own calculation. → Results match.

---

## E. Download

**E1 – Download**
1. Download a file. → CSV is named after the PDF.
2. Open the CSV. → All columns are there, values match the review.
3. Check preference, procedure code and currency. → They are on every item.
4. Import the CSV into SCOPE. → Import works.

---

## F. Full run

1. Log in, create a template, save it and use it.
2. Upload an invoice, extract, review and fix errors.
3. Set procedure code, currency, freight, discount and preferences.
4. Download the CSV and import it into SCOPE. → Everything matches your own calculation.
