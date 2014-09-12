* Accessibilité (Contrôles natifs)

> Source : [Personnaliser l’aspect de boutons radio et checkbox en CSS](http://www.creativejuiz.fr/blog/tutoriels/personnaliser-aspect-boutons-radio-checkbox-css)

> **Note accessibilité :** Aucune image ne doit être utlisée sans couleur fallback. Car en cas de désactivation/erreur de téléchargement des images, les cases ne seraient alors plus visibles.

## Code SASS

```css
/* -----------------------------------------------------------------------------
   Radio
----------------------------------------------------------------------------- */

input[type="radio"]:not(:checked),
input[type="radio"]:checked {

  // Hide standard input
  position: absolute;
  left: -9999px;

  // Label
  + label {
    position: relative;
    padding-left: 18px;
    padding-top: 0;

    // Radio
    &:before {
      content: '';
      position: absolute;
      left: 0;
      top: 0;
      width: 14px;
      height: 14px;
      border: 1px solid #000;
      background: #fff;
      border-radius: 50%;
    }

    // Hover
    &:hover {

      &:before {
        background-color: #f3f3f3;
      }

      &:after {
        background-color: #555;
      }

    }


    // Check
    &:after {
      content: '';
      position: absolute;
      width: 8px;
      height: 8px;
      top: 3px;
      left: 3px;
      font-size: 12px;
      color: #000;
      line-height: 1.2;
      border-radius: 50%;
      background: #000;
    }

  }


  // Focus
  &:focus {

    + label {

      &:before {
        background-color: #f3f3f3;
      }

      &:after {
        background-color: #555;
      }
    }

  }


}

// Not checked
input[type="radio"]:not(:checked) + label:after {
  display: none;
}

// Checked
input[type="radio"]:checked + label:after {
  display: block;
}
```

## Code CSS

```css

/* -----------------------------------------------------------------------------
   Checkox
----------------------------------------------------------------------------- */

/* Label */
input[type="checkbox"]:not(:checked) + label,
input[type="checkbox"]:checked + label {
  position: relative;
  padding-left: 18px;
  padding-top: 0;
}

/* Hide standard input */
input[type="checkbox"]:not(:checked),
input[type="checkbox"]:checked {
  position: absolute;
  left: -9999px;
}

/* Borders */
input[type="checkbox"]:not(:checked) + label:before,
input[type="checkbox"]:checked + label:before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  width: 12px;
  height: 12px;
  border: 1px solid #000;
  background: #fff;
}

/* Focus/Hover */
input[type="checkbox"]:checked:focus + label:before,
input[type="checkbox"]:not(:checked):focus + label:before,
input[type="checkbox"] + label:hover:before {
  background-color: #f3f3f3;
}



/* Check */
input[type="checkbox"]:not(:checked) + label:after,
input[type="checkbox"]:checked + label:after {
  content: '';
  position: absolute;
  width: 10px;
  height: 10px;
  top: 2px;
  left: 2px;
  font-size: 12px;
  color: #000;
  line-height: 1.2;
  background: #000;
}

/* Focus/Hover */
input[type="checkbox"]:checked:focus + label:after,
input[type="checkbox"]:not(:checked):focus + label:after,
input[type="checkbox"] + label:hover:after {
  background-color: #555;
}



/* Not checked */
input[type="checkbox"]:not(:checked) + label:after {
  display: none;
}

/* Checked */
input[type="checkbox"]:checked + label:after {
  display: block;
}


/* -----------------------------------------------------------------------------
   Radio
----------------------------------------------------------------------------- */

/* Label */
input[type="radio"]:not(:checked) + label,
input[type="radio"]:checked + label {
  position: relative;
  padding-left: 18px;
  padding-top: 0;
}

/* Hide standard input */
input[type="radio"]:not(:checked),
input[type="radio"]:checked {
  position: absolute;
  left: -9999px;
}

/* Borders */
input[type="radio"]:not(:checked) + label:before,
input[type="radio"]:checked + label:before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  width: 12px;
  height: 12px;
  border: 1px solid #B4B4B5;
  background: #fff;
  border-radius: 50%;
}

/* Focus/Hover */
input[type="radio"]:checked:focus + label:before,
input[type="radio"]:not(:checked):focus + label:before,
input[type="radio"] + label:hover:before {
  background-color: #f3f3f3;
}



/* Check */
input[type="radio"]:not(:checked) + label:after,
input[type="radio"]:checked + label:after {
  content: '';
  position: absolute;
  width: 9px;
  height: 9px;
  top: 3px;
  left: 3px;
  font-size: 12px;
  color: #000;
  line-height: 1.2;
  border-radius: 50%;
  background: #6b932c;
}

/* Focus/Hover */
input[type="radio"]:checked:focus + label:after,
input[type="radio"]:not(:checked):focus + label:after,
input[type="radio"] + label:hover:after {
  background-color: #555;
}



/* Not checked */
input[type="radio"]:not(:checked) + label:after {
  display: none;
}

/* Checked */
input[type="radio"]:checked + label:after {
  display: block;
}

```
