## Documentation

* [Exemples](http://jqueryui.com/datepicker/#icon-trigger)
* [API](http://api.jqueryui.com/datepicker/)

## Implémentation avec localisation

```js
/* -----------------------------------------------------------------------------
   datePicker
----------------------------------------------------------------------------- */

var datePicker = function() {

  if(window.jQuery.ui === undefined)
    return;

  $.datepicker.regional['fr'] = {
    clearText: 'Effacer', clearStatus: '',
    closeText: 'Fermer', closeStatus: 'Fermer sans modifier',
    prevText: 'Pr&eacute;c', prevStatus: 'Voir le mois pr&eacute;c&eacute;dent',
    nextText: 'Suiv', nextStatus: 'Voir le mois suivant',
    currentText: 'Courant', currentStatus: 'Voir le mois courant',
    monthNames: ['Janvier','F&eacute;vrier','Mars','Avril','Mai','Juin','Juillet','Ao&ucirc;t','Septembre','Octobre','Novembre','D&eacute;cembre'],
    monthNamesShort: ['Jan','F&eacute;v','Mar','Avr','Mai','Jun','Jul','Ao&ucirc;','Sep','Oct','Nov','D&eacute;c'],
    monthStatus: 'Voir un autre mois', yearStatus: 'Voir un autre ann&eacute;e',
    weekHeader: 'Sm', weekStatus: '',
    dayNames: ['Dimanche','Lundi','Mardi','Mercredi','Jeudi','Vendredi','Samedi'],
    dayNamesShort: ['Dim','Lun','Mar','Mer','Jeu','Ven','Sam'],
    dayNamesMin: ['D','L','M','M','J','V','S'],
    dayStatus: 'Utiliser DD comme premier jour de la semaine', dateStatus: 'Choisir le DD, MM d',
    dateFormat: 'dd/mm/yy', firstDay: 1,
    initStatus: 'Choisir la date', isRTL: false,
    buttonImage: "assets/img/calendar.png",
    showOn: 'both'
  };

  $.datepicker.setDefaults($.datepicker.regional['fr']);
  $('.datepicker').datepicker();

};


$(document).ready(function() {
  datePicker();
});
```