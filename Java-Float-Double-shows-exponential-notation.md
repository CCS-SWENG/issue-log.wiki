# Scenario
A big number was being displayed with an exponential notation on the application user interface. e.g., 6542465322 would be displayed as 6.542465322E9.

# Analysis
Turns out that if the big number or a floating point number stored in float or double variable on Java would convert the number to exponential value by default. 

# Fix
Convert the big number to BigDecimal and use plainString version of the number:

      case Types.NUMERIC: case Types.DECIMAL: case Types.FLOAT: case Types.DOUBLE:
	  double val = res.getDouble(i);
	  val = BigDecimal.valueOf(val)
	  .setScale(2, RoundingMode.HALF_UP)
	  .doubleValue();
      String str = val.toPlainString();
          ...................

As an extension, when the number is indexed to Solr into a float/double field, the BigDecimal numbers get converted back to exponential notation. To fix that issue, Solr field data type was converted to currency for the currency fields and to string for non-currency values like below:

     <field name="f____aggre" type="currency"/>