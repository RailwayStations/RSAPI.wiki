Welcome to the RSAPI wiki!

# SQL-Statements

## Move a station to a different country.

If the station doesn't have a photo, you can simply update the country code.

If the station has already a photo it is necessary to first create a duplicate station in the new country:

Select the current station:

```sql
SELECT * FROM `stations` WHERE id = 'Z417'
```

Insert a new station with the same data, but different countryCode:

```sql
INSERT INTO `stations` (`countryCode`, `id`, `uicibnr`, `dbibnr`, `DS100`, `title`, `lat`, `lon`, `eva_id`, `active`) VALUES`
`('nl', 'Z417', NULL, NULL, '', 'Bocholtz', 50.81698064341172, 6.005632808803409, NULL, b'1');
````

Select the photo:

```sql
SELECT * FROM `photos` where countryCode = 'de' and id = 'Z417'
```

Update the countryCode of the photo:

```sql
UPDATE `photos` set countryCode = 'nl' where countryCode = 'de' and id = 'Z417'
```

Delete station from wrong country:

```sql
delete from `stations` WHERE countryCode = 'de' and id = 'Z417'
```
