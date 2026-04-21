# Rubrica Telefonica Demo

Demo separata con:

- `frontend/`: Angular 21
- `backend/`: PHP puro con API REST e persistenza su file JSON

## Funzioni

- elenco contatti
- ricerca per nome, telefono, email o azienda
- creazione contatto
- modifica contatto
- eliminazione contatto

## Avvio frontend

```powershell
cd C:\back-pressure-candidate\phonebook-demo\frontend
npm.cmd start
```

## Avvio backend PHP

Serve PHP installato localmente. Poi:

```powershell
cd C:\back-pressure-candidate\phonebook-demo\backend\public
php -S localhost:8000
```

API disponibile su `http://localhost:8000/contacts`.

## Dati

I contatti vengono salvati in:

`C:\back-pressure-candidate\phonebook-demo\backend\storage\contacts.json`
"# phonebook-demo-angular" 
