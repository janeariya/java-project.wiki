# ประเทศใดบ้างที่ใช้ภาษาอังกฤษเป็นภาษาทางการ

**Join
*SELECT country.Name 
FROM country, countrylanguage 
WHERE country.Code=countrylanguage.CountryCode 
      AND countrylanguage.Language="English" 
      AND countrylanguage.IsOfficial="T"

** Sub-query
*SELECT Name 
FROM country 
WHERE country.Code in (SELECT countryCode FROM countrylanguage WHERE LANGUAGE="English" AND isOfficial = "T")