# Conception BDD

## Users
* id
* firstname
* lastname
* email
* password
* birthDate
* inscriptionDate
* rememberToken
* admin

## Classes
* id
* name
* createur -> users.id

## Lessons
* id
* name
* date
* createur -> users.id
* idClass -> classes.id

## Notes
* id
* owner -> users.id

