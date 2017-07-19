Week 2 Notes

- validate your data (http://php.net/manual/en/filter.filters.validate.php)  
var_dump(filter_var($address, FILTER_VALIDATE_EMAIL));  

var_dump(filter_var(100, FILTER_VALIDATE_INT));
