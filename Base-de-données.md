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
* school -> school.id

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

## Shcool
* id
* name
* location -> location.id

## Location
* id
* npa
* city
* country
* adresse


