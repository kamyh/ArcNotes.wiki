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
* school
* scholarDate
* createur -> users.id

## Lessons
* id
* name
* date
* createur -> users.id
* idClass -> classes.id

## Notes
* id
* path ???
* creationDate
* owner -> users.id

