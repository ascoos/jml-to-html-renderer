# Μετατροπή κώδικα JML σε HTML

Αυτή η μελέτη περίπτωσης δείχνει πώς το **Ascoos OS** παίρνει ένα καθαρό, μικρό, ασφαλές `.jml` αρχείο και το μετατρέπει **αυτόματα** σε πλήρες και έγκυρο HTML5.

---

## Σκοπός
- Αυτόματη μετατροπή JML σε HTML5  
- Μείωση κώδικα σε σχέση με χειροκίνητο HTML

---

## Τεκμηρίωση JML
- [JML (JSON-style Markup Language)](https://github.com/ascoos/jml/blob/main/README-GR.md)
- [JML Specification](https://github.com/ascoos/jml/blob/main/JML_SPEC-GR.md)
- [JML vs HTML – Η Απόλυτη Σύγκριση](https://github.com/ascoos/jml/blob/main/JML_vs_HTML_comparison-el.md)

---

## Κύριες Κλάσεις του Ascoos OS
- **THTML** : JML parser + HTML generator   
- **TFilesHandler** : Ασφαλής εγγραφή του παραγόμενου HTML σε αρχείο

---

## Δομή Αρχείων
Η υλοποίηση βρίσκεται σε ένα αρχείο PHP:
- [`jml_to_html_renderer.php`](https://github.com/ascoos/jml-to-html-renderer/blob/main/jml_to_html_renderer.php)

Περιλαμβάνει όλη τη λογική: ερμηνεία JML, μετατροπή σε HTML, αποθήκευση σε αρχείο HTML.

---

## Προαπαιτούμενα
1. PHP ≥ 8.2  
2. Εγκατεστημένο το **Ascoos OS** ή το [`AWES 26`](https://awes.ascoos.com)  

---

## Ροή Εκτέλεσης
1. Διαμόρφωση των ιδιοτήτων λειτουργίας.  
2. Αρχικοποίηση των κλάσεων.  
3. Δήλωση της συμβολοσειράς `JML`.  
4. Ανάλυση συμβολοσειράς JML σε HTML. 
5. Χειροκίνητη προσθήκη του DOCTYPE. 
6. Αποθήκευση του παραγόμενου HTML σε αρχείο. 
7. Προβολή του παραγόμενου HTML κώδικα.
8. Απελευθέρωση πόρων και χειριστών.

---

## Παράδειγμα Κώδικα
```jml
html:lang('en') {
  head {
    title {`Untitled-1`}
    meta:charset('utf-8')
    meta:name('description'),content('')
    link:rel('icon'),type('image/x-icon'),href('./favicon.ico')
  }
  body {
    h1{`Hello JML World`}
  }
}
```

---

## Αναμενόμενο Αποτέλεσμα
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Untitled-1</title>
    <meta name="description" content="">
    <link rel="icon" type="image/x-icon" href="./favicon.ico">
</head>
<body>
    <h1>Hello JML World</h1>
</body>
</html>
```

---

## Πόροι
- [Τεκμηρίωση Ascoos OS](https://docs.ascoos.com/os)  
- [Επίσημη ιστοσελίδα Ascoos OS](https://os.ascoos.com)  
- [AWES Studio](https://awes.ascoos.com)  
- [GitHub Repository](https://github.com/ascoos/os)

---

## Άδεια Χρήσης
Αυτή η μελέτη καλύπτεται από την Ascoos General License (AGL). Δείτε το [LICENSE.md](https://github.com/ascoos/os/blob/main/LICENSE-GR.md).