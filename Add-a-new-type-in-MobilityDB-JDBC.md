# Add a new type in MobilityDB-JDBC

***
MobilityDB-JDBC as of September 2022 supports the MobilityDB types:
* **Time Types**
  * Period
  * PeriodSet
  * TimestampSet
* **Box Types**
  * TBox
  * STBox
* **Temporal Types**
  * TBool
  * TFloat
  * TGeogPoint
  * TGeomPoint
  * TInt
  * TText

This document explains the steps to add a type in MobilityDB-JDBC.

First of all, we will need to know to where the new type belongs to: _Time_, _Box_, or _Temporal_ type.

 * **In the case it belongs to Time or Box types** 
1. Go to the corresponding package and create a new class (Let's take as an example _STBox_).
2. This class should extend from _DataType_.
> public class STBox extends DataType {...}
3. Add the annotation with the name of the type.
> @TypeName(name = "stbox")
4. Create all the constructors and properties required.
5. Override the methods _getValue_, _setValue_ and _equals_.
6. Create a validation method, that will check that the value received is compliant with the type's rules.

* **In the case it belongs to Temporal types**
1. Create the package for the new type.
2. Inside the package, create a new class for the base type (Let's take as an example _TBool_).
3. This class should extend from TemporalDataType.
> public class TBool extends TemporalDataType\<Boolean\> {...}
3. Add the annotation with the name of the type.
> @TypeName(name = "tbool")
4. Create all the constructors required.
5. Override the method _setValue_.
6. Create the method _getSingleTemporalValue_.
> public static TemporalValue<Boolean> getSingleTemporalValue(String value) {...}
7. Create the method _compareValue_.
> public static int compareValue(Boolean first, Boolean second) {...}
8. Under the same package, create the classes for the subtypes that will extend the subtype and will contain the constructors for the subtypes. For example, for TBool we need to create the classes TBoolInst. TBoolInstSet, TBoolSeq, TBoolSeqSet.
>public class TBoolInst extends TInstant\<Boolean\> {...}

After following the previous steps:
1. Add the type to the _DataTypeHandler_, so it can be registered.
2. Create the integration tests for the added type, in case it belongs to Temporal types create a test for the base type and all of the subtypes.
   Add the type to the _BaseIntegrationTest_ to the list it corresponds to, all the test classes created should extend _BaseIntegrationTest_.
>   private static final String[] timeTypes = new String[] { "period", "periodset", "timestampset" };
    
3. Create the unit tests for the added type and subtype in case of temporal types.
   Add the type to the class _DataTypeHandlerTest_.
4. Check that the code is passing the conditions in SonarQube. There shouldn't be code smells, vulnerabilities or bugs; the code should have at least 80% coverage. It is better to keep it above that percentage, now it has 90%.