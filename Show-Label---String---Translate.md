Για να δούμε το Label (π.χ. LBL_SOME_STRING) που χρησιμοποιείται σε κάποιο σημείο ανοίγουμε το αρχείο
`includes/runtime/LanguageHandler.php` όπου περίπου στη γραμμή 44 αλλάζουμε το
```javascript
return $translatedString;
```
σε 
```javascript
return $key . "-->" . $translatedString;
```
τότε στο Vtiger θα βλέπουμε και την ετικέτα και τη μετάφραση που έχει.