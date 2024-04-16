**Features**
* Tier2 and Eplan XML data comparison.
* Tier2 and Eplan XML schema comparison.
* Able to customize the compare logic for XML data & XML schema based on the element tags.
* We can exclude certain properties from being compared for differences when comparing the XML data.
* Validation of XML data file with its schema file.
* We can change the XML data property values and can write those changes to an XML file.

<br>

**Application use case:**
In order to know the differences of two XML data(Tier2 & Eplan). We have to follow 2 steps
1. Compare XML schema
2. Compare XML data

First we start with comparing two schema files(Tier2 & Eplan schema), if both schemas are same we can check for XML data compare logic in-order to know the properties differences. Xml schema compare logic tells us if there are any additioal or absence of properties in Tier2.

**XML data Compare Results:**
<details>
  <summary>Sample XML data</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<epcraTier2Dataset xmlns="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" version="1.0.0">
    <dataset reportyear="2023">
        <facilities>
            <facility recordid="FATR2023MJ59GM0C203F">
                <facilityName>Test Facility Addivant USA LLC At Alabama</facilityName>
                <streetAddress>
                    <street>43300 AL-225</street>
                    <city>Bay Minette</city>
                    <state>AL</state>
                    <zipcode>36507</zipcode>
                </streetAddress>
                <mailingAddress>
                    <street></street>
                    <city></city>
                    <state></state>
                    <zipcode></zipcode>
                    <country></country>
                </mailingAddress>
                <county>Baldwin</county>
                <fireDistrict></fireDistrict>
                <latLong>
                    <latitude>30.856493</latitude>
                    <longitude>-87.865187</longitude>
                </latLong>
                <department></department>
                <notes></notes>
                <sitePlanAttached>false</sitePlanAttached>
                <siteCoordAbbrevAttached>false</siteCoordAbbrevAttached>
                <dikeDescriptionAttached>false</dikeDescriptionAttached>
                <facilityInfoSameAsLastYear>false</facilityInfoSameAsLastYear>
                <nameAndTitleOfCertifier>Qian</nameAndTitleOfCertifier>
                <dateSigned>2023-12-07</dateSigned>
                <feesTotal>30.856493</feesTotal>
                <manned>false</manned>
                <maxNumOccupants>0</maxNumOccupants>
                <subjectToChemAccidentPrevention>false</subjectToChemAccidentPrevention>
                <subjectToEmergencyPlanning>false</subjectToEmergencyPlanning>
                <stateFields>
                    <stateField required="true">
                        <label>Master ID Number</label>
                        <t2sFieldname>State05Text</t2sFieldname>
                        <data>111</data>
                    </stateField>
                    <stateField required="true">
                        <label>Valid e-mail address for your proof of receipt</label>
                        <t2sFieldname>State06Text</t2sFieldname>
                        <data>Qian.Wang@utdallas.edu</data>
                    </stateField>
                </stateFields>
                <lastModified>2023-12-07</lastModified>
                <contactIds>
                    <contactId linkId="CKTR2023MJ59L50C603K">CTTR2023P5EF3C0002KT</contactId>
                </contactIds>
                <chemicals>
                    <chemical recordid="CVTR2023MJ59L80C703L">
                        <chemName>1-undecene</chemName>
                        <casNumber>28761-27-5</casNumber>
                        <ehs>false</ehs>
                        <pure>true</pure>
                        <mixture>false</mixture>
                        <solid>false</solid>
                        <liquid>true</liquid>
                        <gas>false</gas>
                        <hazards>
                            <hazard>
                                <category>Explosive</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Flammable (gases, aerosols, liquids, or solids)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Oxidizer (liquid, solid or gas)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Self-reactive</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Pyrophoric (liquid or solid)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Pyrophoric Gas</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Self-heating</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Organic peroxide</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Corrosive to metal</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Gas under pressure (compressed gas)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>In contact with water emits flammable gas</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Combustible Dust</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Acute toxicity (any route of exposure)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Skin corrosion or irritation</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Serious eye damage or eye irritation</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Respiratory or skin sensitization</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Germ cell mutagenicity</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Carcinogenicity</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Reproductive toxicity</category>
                                <value>true</value>
                            </hazard>
                            <hazard>
                                <category>Specific target organ toxicity(single or repeated exposure)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Aspiration hazard</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Simple Asphyxiant</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Hazard Not Otherwise Classified</category>
                                <value>false</value>
                            </hazard>
                        </hazards>
                        <aveAmount>2222222</aveAmount>
                        <aveAmountCode>12</aveAmountCode>
                        <maxAmount>2222222222</maxAmount>
                        <maxAmountCode>13</maxAmountCode>
                        <sameAsLastYear>false</sameAsLastYear>
                        <daysOnSite>11</daysOnSite>
                        <maxAmtLargestContainer>222222</maxAmtLargestContainer>
                        <belowReportingThresholds>false</belowReportingThresholds>
                        <confidentialStorageLocs>false</confidentialStorageLocs>
                        <tradeSecret>false</tradeSecret>
                        <lastModified>2019-12-16</lastModified>
                        <storageLocations>
                            <storageLocation recordid="CLTR2023MJ59MF0C803M">
                                <locationDescription>43300 AL-225, Bay Minette, AL 36507</locationDescription>
                                <storageType>Battery</storageType>
                                <pressure>Greater than ambient pressure</pressure>
                                <temperature>Greater than ambient temperature</temperature>
                                <amount unit="kilograms">111111</amount>
                            </storageLocation>
                        </storageLocations>
                    </chemical>
                </chemicals>
                <facilityIds>
                    <facilityId recordid="FDTR2023MJ59GM0C303G" type="D-U-N-S">
                        <id>N/A</id>
                    </facilityId>
                    <facilityId recordid="FDTR2023MJ59GM0C403H" type="NAICS">
                        <id>325992</id>
                        <description>Photographic Film, Paper, Plate, and Chemical Manufacturing</description>
                    </facilityId>
                </facilityIds>
            </facility>
        </facilities>
        <contacts>
            <contact recordid="CTTR2023P5EF3C0002KT">
                <firstName>Wang</firstName>
                <lastName>Qian</lastName>
                <title>Manager</title>
                <email>Qian.Wang@utdallas.edu</email>
                <mailingAddress>
                    <street>537 Johansen Expy</street>
                    <city>Fairbanks</city>
                    <state>AK</state>
                    <zipcode>99701</zipcode>
                    <country>USA</country>
                </mailingAddress>
                <contactTypes>
                    <contactType>Owner / Operator</contactType>
                    <contactType>Emergency Contact</contactType>
                    <contactType>Tier II Information Contact</contactType>
                </contactTypes>
                <phones>
                    <phone recordid="PHTR2023P5EF3C0007MW">
                        <phoneNumber>907-451-9900</phoneNumber>
                        <phoneType>Mobile - Cell</phoneType>
                    </phone>
                    <phone recordid="PHTR2023P5EF3C0008MW">
                        <phoneNumber>907-451-9901</phoneNumber>
                        <phoneType>24-hour</phoneType>
                    </phone>
                </phones>
                <lastModified>2019-12-19</lastModified>
            </contact>
        </contacts>
    </dataset>
</epcraTier2Dataset>

```
</details>

**1. Amount Tag**

**Tier2 data**

```xml
<storageLocations>
  <storageLocation recordid="CLTR2023MJ59MF0C803M">
    .......................
    .......................
    <amount unit="kilograms">111111</amount>
  </storageLocation>
</storageLocations>

```
**Eplan data**

```xml
<storageLocations>
  <storageLocation recordid="CLTR2023MJ59MF0C803M">
     .......................
     .......................
     <amount unit="grams">1111111</amount>
   </storageLocation>
</storageLocations>

```

**Output:**

\<Amount\>: Unit for tier2 is kilograms but for eplan is grams <br>
\<Amount\>: Value for tier2 is 111111 but for eplan is 1111111

**2. Chemicals Tag**

**Tier2 data**

```xml
<chemicals>
    <chemical recordid="CVTR2023MJ59L80C703L">
        <chemName>1-undecene</chemName>
        <casNumber>28761-27-5</casNumber>
        <ehs>false</ehs>
        <pure>true</pure>
        <mixture>false</mixture>
        <solid>false</solid>
        <liquid>true</liquid>
        <gas>false</gas>
        <hazards>
            <hazard>
                <category>Explosive</category>
                <value>false</value>
            </hazard>
            ..................................
            ..................................
            ..................................
            ..................................
        </hazards>
        <aveAmount>2222222</aveAmount>
        <aveAmountCode>12</aveAmountCode>
        <maxAmount>2222222222</maxAmount>
        <maxAmountCode>14</maxAmountCode>
        <sameAsLastYear>false</sameAsLastYear>
        <daysOnSite>11</daysOnSite>
        <maxAmtLargestContainer>222222</maxAmtLargestContainer>
        <belowReportingThresholds>false</belowReportingThresholds>
        <confidentialStorageLocs>false</confidentialStorageLocs>
        <tradeSecret>false</tradeSecret>
        <lastModified>2019-12-16</lastModified>
        .......................................
        .......................................
        .......................................
    </chemical>
</chemicals>
```

**Eplan data**

```xml
<chemicals>
    <chemical recordid="CVTR2023MJ59L80C703L">
        <chemName>1-undecene</chemName>
        <casNumber>28761-27-5</casNumber>
        <ehs>true</ehs>
        <pure>true</pure>
        <mixture>false</mixture>
        <solid>true</solid>
        <liquid>false</liquid>
        <gas>false</gas>
        <hazards>
            <hazard>
                <category>Explosive</category>
                <value>true</value>
            </hazard>
            ..................................
            ..................................
            ..................................
        </hazards>
        <aveAmount>2222222</aveAmount>
        <aveAmountCode>12</aveAmountCode>
        <maxAmount>2222222222</maxAmount>
        <maxAmountCode>13</maxAmountCode>
        <sameAsLastYear>false</sameAsLastYear>
        <daysOnSite>11</daysOnSite>
        <maxAmtLargestContainer>222222</maxAmtLargestContainer>
        <belowReportingThresholds>false</belowReportingThresholds>
        <confidentialStorageLocs>false</confidentialStorageLocs>
        <tradeSecret>false</tradeSecret>
        <lastModified>2019-12-16</lastModified>
        .......................................
        .......................................
        .......................................
    </chemical>
</chemicals>
```

**Output:**

\<Chemical\>: Ehs for tier2 is false but for eplan is true <br>
\<Chemical\>: Solid for tier2 is false but for eplan is true <br>
\<Chemical\>: Liquid for tier2 is true but for eplan is false <br>
\<Hazard\>: Value for tier2 is false but for eplan is true <br>
\<Chemical\>: MaxAmountCode for tier2 is 14 but for eplan is 13 

**3. Facilities Tag**

**Tier2 data**

```xml
<facilities>
    <facility recordid="FATR2023MJ59GM0C203F">
        <facilityName>Test Facility Addivant USA LLC At Alabama</facilityName>
        ................
        ................
        ................
    </facility>
</facilities>
```
**Eplan data**

```xml
<facilities>
    <facility recordid="FATR2023MJ59GM0C203F">
        <facilityName>Test Facility Addivant USA LLC At Alabama</facilityName>
        ................
        ................
        ................
    </facility>
    <facility recordid="FATR2023MJ59GM0C203G">
        <facilityName>Test Facility Addivant USA LLC At Alabama test</facilityName>
        ................
        ................
        ................
    </facility>
</facilities>
```

**Output:**

\<Facilities\> tier2 doesn't have facility names:Test Facility Addivant USA LLC At Alabama test

**Tier2 data**

```xml
<facilities>
    <facility recordid="FATR2023MJ59GM0C203F">
        <facilityName>Test Facility Addivant USA LLC At Alabama</facilityName>
        ..........................
        ..........................
        ..........................
    </facility>
</facilities>
```
**Eplan data**

```xml
<facilities>
    <facility recordid="FATR2023MJ59GM0C203F">
        <facilityName>Test Facility Addivant USA LLC At Alabama Test</facilityName>
        ..................
        ..................
        ..................
    </facility>
    <facility recordid="FATR2023MJ59GM0C203F">
        <facilityName>Test Facility Addivant USA LLC At Alabama Test2</facilityName>
        ..................
        ..................
        ..................
    </facility>
</facilities>
```

**Output:**

\<Facilities\> tier2 doesn't have facility names:Test Facility Addivant USA LLC At Alabama Test, Test Facility Addivant USA LLC At Alabama Test2 <br>
\<Facilities\> tier2 have additional facility names: Test Facility Addivant USA LLC At Alabama

**4. Streetaddress Tag**

**Tier2 data**

```xml
<streetAddress>
    <street>43300 AL-225</street>
    <city>Bay Minette</city>
    <state>AL</state>
    <zipcode>36507</zipcode>
</streetAddress>
```
**Eplan data**

```xml
<streetAddress>
    <street>43300 AL-225</street>
    <city>Bay Minette</city>
    <state>TX</state>
    <zipcode>75080</zipcode>
</streetAddress>
```

**Output:**

\<StreetAddress\>: State for tier2 is AL but for eplan is TX <br>
\<StreetAddress\>: Zipcode for tier2 is 36507 but for eplan is 75080

**5. latLong Tag**

**Tier2 data**

```xml
<latLong>
    <latitude>30.856493</latitude>
    <longitude>-87.865187</longitude>
</latLong>
```
**Eplan data**

```xml
<latLong>
    <latitude>33.856493</latitude>
    <longitude>-77.865187</longitude>
</latLong>
```

**Output:**

\<LatLong\>: Latitude for tier2 is 30.856493 but for eplan is 33.856493 <br>
\<LatLong\>: Longitude for tier2 is -87.865187 but for eplan is -77.865187

**6. stateField Tag**

**Tier2 data**

```xml
<stateField required="true">
    <label>Master ID Number</label>
    <t2sFieldname>State05Text</t2sFieldname>
    <data>111</data>
</stateField>
```
**Eplan data**

```xml
<stateField required="true">
    <label>Master ID Number</label>
    <t2sFieldname>State05Text</t2sFieldname>
    <data>1112</data>
</stateField>
```

**Output:**

\<StateField\>: Data for tier2 is 111 but for eplan is 1112

**XML Schema Compare Results:**
<details>
  <summary>Sample XML schema</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Created with Liquid Technologies Online Tools 1.0 (https://www.liquid-technologies.com) -->
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="epcraTier2Dataset">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="dataset">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element name="facilities">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element maxOccurs="unbounded" name="facility">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="facilityName" type="xs:string" />
                                                    <xs:element name="streetAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedShort" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" />
                                                                <xs:element name="city" />
                                                                <xs:element name="state" />
                                                                <xs:element name="zipcode" />
                                                                <xs:element name="country" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="county" type="xs:string" />
                                                    <xs:element name="fireDistrict" />
                                                    <xs:element name="latLong">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="latitude" type="xs:decimal" />
                                                                <xs:element name="longitude" type="xs:decimal" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="department" />
                                                    <xs:element name="notes" />
                                                    <xs:element name="sitePlanAttached" type="xs:boolean" />
                                                    <xs:element name="siteCoordAbbrevAttached" type="xs:boolean" />
                                                    <xs:element name="dikeDescriptionAttached" type="xs:boolean" />
                                                    <xs:element name="facilityInfoSameAsLastYear" type="xs:boolean" />
                                                    <xs:element name="nameAndTitleOfCertifier" type="xs:string" />
                                                    <xs:element name="dateSigned" type="xs:date" />
                                                    <xs:element name="feesTotal" type="xs:decimal" />
                                                    <xs:element name="manned" type="xs:boolean" />
                                                    <xs:element name="maxNumOccupants" type="xs:unsignedByte" />
                                                    <xs:element name="subjectToChemAccidentPrevention" type="xs:boolean" />
                                                    <xs:element name="subjectToEmergencyPlanning" type="xs:boolean" />
                                                    <xs:element name="stateFields">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="stateField">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="label" type="xs:string" />
                                                                            <xs:element name="t2sFieldname" type="xs:string" />
                                                                            <xs:element name="data" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="required" type="xs:boolean" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                    <xs:element name="contactIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="contactId">
                                                                    <xs:complexType>
                                                                        <xs:simpleContent>
                                                                            <xs:extension base="xs:string">
                                                                                <xs:attribute name="linki" type="xs:string" use="required" />
                                                                            </xs:extension>
                                                                        </xs:simpleContent>
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="chemicals">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="chemical">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="chemName" type="xs:string" />
                                                                            <xs:element name="casNumber" type="xs:string" />
                                                                            <xs:element name="ehs" type="xs:boolean" />
                                                                            <xs:element name="pure" type="xs:boolean" />
                                                                            <xs:element name="mixture" type="xs:boolean" />
                                                                            <xs:element name="solid" type="xs:boolean" />
                                                                            <xs:element name="liquid" type="xs:boolean" />
                                                                            <xs:element name="gas" type="xs:boolean" />
                                                                            <xs:element name="hazards">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element maxOccurs="unbounded" name="hazard">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="category" type="xs:string" />
                                                                                                    <xs:element name="value" type="xs:boolean" />
                                                                                                </xs:sequence>
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                            <xs:element name="aveAmount" type="xs:unsignedInt" />
                                                                            <xs:element name="aveAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmount" type="xs:unsignedInt" />
                                                                            <xs:element name="maxAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="sameAsLastYear" type="xs:boolean" />
                                                                            <xs:element name="daysOnSite" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmtLargestContainer" type="xs:unsignedInt" />
                                                                            <xs:element name="belowReportingThresholds" type="xs:boolean" />
                                                                            <xs:element name="confidentialStorageLocs" type="xs:boolean" />
                                                                            <xs:element name="tradeSecret" type="xs:boolean" />
                                                                            <xs:element name="lastModified" type="xs:date" />
                                                                            <xs:element name="storageLocations">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element name="storageLocation">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="locationDescription" type="xs:string" />
                                                                                                    <xs:element name="storageType" type="xs:string" />
                                                                                                    <xs:element name="pressure" type="xs:string" />
                                                                                                    <xs:element name="temperature" type="xs:string" />
                                                                                                    <xs:element name="amount">
                                                                                                        <xs:complexType>
                                                                                                            <xs:simpleContent>
                                                                                                                <xs:extension base="xs:unsignedInt">
                                                                                                                    <xs:attribute name="unit" type="xs:string" use="required" />
                                                                                                                </xs:extension>
                                                                                                            </xs:simpleContent>
                                                                                                        </xs:complexType>
                                                                                                    </xs:element>
                                                                                                </xs:sequence>
                                                                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="facilityIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="facilityId">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="id" type="xs:string" />
                                                                            <xs:element minOccurs="0" name="description" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                        <xs:attribute name="type" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                            <xs:element name="contacts">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="contact">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="firstName" type="xs:string" />
                                                    <xs:element name="lastName" type="xs:string" />
                                                    <xs:element name="title" type="xs:string" />
                                                    <xs:element name="email" type="xs:string" />
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedInt" />
                                                                <xs:element name="country" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="contactTypes">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="contactType" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="phones">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="phone">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="phoneNumber" type="xs:string" />
                                                                            <xs:element name="phoneType" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                        </xs:sequence>
                        <xs:attribute name="reportyear" type="xs:unsignedShort" use="required" />
                    </xs:complexType>
                </xs:element>
            </xs:sequence>
            <xs:attribute name="version" type="xs:string" use="required" />
        </xs:complexType>
    </xs:element>
</xs:schema>
```
</details>

**1. Attribute**

**Tier2 schema**

```xml
<xs:element name="epcraTier2Dataset">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="dataset">
                <xs:complexType>
                    <xs:sequence>
                        <xs:element name="facilities">
                            ......................
                            ......................
                        </xs:element>
                        <xs:element name="contacts">
                             ....................
                             ....................
                        </xs:element>
                    </xs:sequence>
                    <xs:attribute name="reportyear" type="xs:unsignedShort" use="required" />
                </xs:complexType>
            </xs:element>
        </xs:sequence>
        <xs:attribute name="version" type="xs:string" use="required" />
    </xs:complexType>
</xs:element>
</xs:schema>
```
**Eplan schema**

```xml
<xs:element name="epcraTier2Dataset">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="dataset">
                <xs:complexType>
                    <xs:sequence>
                        <xs:element name="facilities">
                            ......................
                            ......................
                        </xs:element>
                        <xs:element name="contacts">
                             ....................
                             ....................
                        </xs:element>
                    </xs:sequence>
                    <xs:attribute name="year" type="xs:unsignedShort" use="required" />
                </xs:complexType>
            </xs:element>
        </xs:sequence>
        <xs:attribute name="version" type="xs:string" use="required" />
    </xs:complexType>
</xs:element>
</xs:schema>
```

**Output:**

\<Element\> complexType of tier2 is different from eplan for \<Element name= epcraTier2Dataset\> <br>
\<ComplexType\> tier2 \<sequence\> schema differs from eplan for \<Element name =epcraTier2Dataset\> <br>
\<Element\> complexType of tier2 is different from eplan for \<Element name= dataset\> <br>
\<ComplexType\> tier2 \<sequence\> schema differs from eplan for \<Element name =dataset\> <br>
\<ComplexType\> Tier2 have an additional attributes: reportyear for \<Element name =dataset\> <br>
\<ComplexType\> Tier2 doesn't have an attributes: year for \<Element name =dataset\>

**2. Sequence**

**Tier2 schema**

```xml
<xs:element name="epcraTier2Dataset">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="dataset">
                <xs:complexType>
                    <xs:sequence>
                        ..........................
                        ..........................
                        <xs:element name="contacts">
                            <xs:complexType>
                                <xs:sequence>
                                    <xs:element name="contact">
                                        <xs:complexType>
                                            <xs:sequence>
                                                ................................
                                                ................................
                                                <xs:element name="mailingAddress">
                                                    <xs:complexType>
                                                        <xs:sequence>
                                                            <xs:element name="street" type="xs:string" />
                                                            <xs:element name="city"type="xs:string" />
                                                            <xs:element name="state" type="xs:string" />
                                                            <xs:element name="zipcode" type="xs:string" />
                                                            <xs:element name="country" type="xs:string" />
                                                        </xs:sequence>
                                                    </xs:complexType>
                                                </xs:element>
                                                ...............................................
                                                ...............................................
                                            </xs:sequence>
                                            <xs:attribute name="recordid" type="xs:string" use="required" />
                                        </xs:complexType>
                                    </xs:element>
                                </xs:sequence>
                            </xs:complexType>
                        </xs:element>
                    </xs:sequence>
                    <xs:attribute name="reportyear" type="xs:unsignedShort" use="required" />
                </xs:complexType>
            </xs:element>
        </xs:sequence>
        <xs:attribute name="version" type="xs:string" use="required" />
    </xs:complexType>
</xs:element>
</xs:schema>
```
**Eplan schema**

```xml
<xs:element name="epcraTier2Dataset">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="dataset">
                <xs:complexType>
                    <xs:sequence>
                        ..........................
                        ..........................
                        <xs:element name="contacts">
                            <xs:complexType>
                                <xs:sequence>
                                    <xs:element name="contact">
                                        <xs:complexType>
                                            <xs:sequence>
                                                ................................
                                                ................................
                                                <xs:element name="mailingAddress">
                                                    <xs:complexType>
                                                        <xs:sequence>
                                                            <xs:element name="street" />
                                                            <xs:element name="city" />
                                                            <xs:element name="state" />
                                                            <xs:element name="zipcode" />
                                                            <xs:element name="country" />
                                                        </xs:sequence>
                                                    </xs:complexType>
                                                </xs:element>
                                                ...............................................
                                                ...............................................
                                            </xs:sequence>
                                            <xs:attribute name="recordid" type="xs:string" use="required" />
                                        </xs:complexType>
                                    </xs:element>
                                </xs:sequence>
                            </xs:complexType>
                        </xs:element>
                    </xs:sequence>
                    <xs:attribute name="reportyear" type="xs:unsignedShort" use="required" />
                </xs:complexType>
            </xs:element>
        </xs:sequence>
        <xs:attribute name="version" type="xs:string" use="required" />
    </xs:complexType>
</xs:element>
</xs:schema>
```

**Output:**

\<Element\> complexType of tier2 is different from eplan for \<Element name= epcraTier2Dataset\> <br>
\<ComplexType\> tier2 \<sequence\> schema differs from eplan for \<Element name =epcraTier2Dataset\> <br>
\<Element\> complexType of tier2 is different from eplan for \<Element name= dataset\> <br>
\<ComplexType\> tier2 \<sequence\> schema differs from eplan for \<Element name =dataset\> <br>
\<Element\> complexType of tier2 is different from eplan for \<Element name= contacts\> <br>
\<ComplexType\> tier2 \<sequence\> schema differs from eplan for \<Element name =contacts\> <br>
\<Element\> complexType of tier2 is different from eplan for \<Element name= contact\> <br>
\<ComplexType\> tier2 \<sequence\> schema differs from eplan for \<Element name =contact\> <br>
\<Element\> complexType of tier2 is different from eplan for \<Element name= mailingAddress\> <br>
\<ComplexType\> tier2 \<sequence\> schema differs from eplan for \<Element name =mailingAddress\> <br>
\<Sequence\> Tier2 has an Element type as xs:string but eplan has an Element type as null for \<Element name =country\> <br>
\<Sequence\> Tier2 has an Element type as xs:unsignedInt but eplan has an Element type as null for \<Element name =zipcode\> <br>
\<Sequence\> Tier2 has an Element type as xs:string but eplan has an Element type as null for \<Element name =state\> <br>
\<Sequence\> Tier2 has an Element type as xs:string but eplan has an Element type as null for \<Element name =city\> <br>
\<Sequence\> Tier2 has an Element type as xs:string but eplan has an Element type as null for \<Element name =street\> <br>


**North Carolina Tier2 and Eplan test Data:**

# TEST-1(year-2022)

<details>
  <summary>Tier2 XML data</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<epcraTier2Dataset xmlns="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" version="1.0.0">
    <dataset reportyear="2022">
        <facilities>
            <facility recordid="FATR2022MJ1YFW066ZXK">
                <facilityName>Test Facility At North Carolina</facilityName>
                <streetAddress>
                    <street>6101 Orr Rd</street>
                    <city>Charlotte</city>
                    <state>NC</state>
                    <zipcode>28213</zipcode>
                </streetAddress>
                <mailingAddress>
                    <street></street>
                    <city></city>
                    <state></state>
                    <zipcode></zipcode>
                    <country></country>
                </mailingAddress>
                <county>Mecklenburg</county>
                <fireDistrict></fireDistrict>
                <latLong>
                    <latitude>35.261563</latitude>
                    <longitude>-80.761277</longitude>
                </latLong>
                <department></department>
                <notes></notes>
                <sitePlanAttached>false</sitePlanAttached>
                <siteCoordAbbrevAttached>false</siteCoordAbbrevAttached>
                <dikeDescriptionAttached>false</dikeDescriptionAttached>
                <facilityInfoSameAsLastYear>false</facilityInfoSameAsLastYear>
                <nameAndTitleOfCertifier>Qian</nameAndTitleOfCertifier>
                <dateSigned>2023-01-02</dateSigned>
                <feesTotal></feesTotal>
                <manned>true</manned>
                <maxNumOccupants>12</maxNumOccupants>
                <subjectToChemAccidentPrevention>false</subjectToChemAccidentPrevention>
                <subjectToEmergencyPlanning>false</subjectToEmergencyPlanning>
                <lastModified>2024-04-01</lastModified>
                <contactIds>
                    <contactId linkId="CKTR2022MJ1YJU06AZXP">CTTR2022P5EF3C0002KT</contactId>
                </contactIds>
                <chemicals>
                    <chemical recordid="CVTR2022MJ1YJX06BZXQ">
                        <chemName>METHACROLEIN DIACETATE</chemName>
                        <casNumber>10476-95-6</casNumber>
                        <ehs>true</ehs>
                        <pure>true</pure>
                        <mixture>false</mixture>
                        <solid>false</solid>
                        <liquid>true</liquid>
                        <gas>false</gas>
                        <hazards>
                            <hazard>
                                <category>Explosive</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Flammable (gases, aerosols, liquids, or solids)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Oxidizer (liquid, solid or gas)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Self-reactive</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Pyrophoric (liquid or solid)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Pyrophoric Gas</category>
                                <value>true</value>
                            </hazard>
                            <hazard>
                                <category>Self-heating</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Organic peroxide</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Corrosive to metal</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Gas under pressure (compressed gas)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>In contact with water emits flammable gas</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Combustible Dust</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Acute toxicity (any route of exposure)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Skin corrosion or irritation</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Serious eye damage or eye irritation</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Respiratory or skin sensitization</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Germ cell mutagenicity</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Carcinogenicity</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Reproductive toxicity</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Specific target organ toxicity(single or repeated exposure)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Aspiration hazard</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Simple Asphyxiant</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Hazard Not Otherwise Classified</category>
                                <value>false</value>
                            </hazard>
                        </hazards>
                        <aveAmount>234</aveAmount>
                        <aveAmountCode>02</aveAmountCode>
                        <maxAmount>234</maxAmount>
                        <maxAmountCode>02</maxAmountCode>
                        <sameAsLastYear>false</sameAsLastYear>
                        <daysOnSite>11</daysOnSite>
                        <maxAmtLargestContainer>234</maxAmtLargestContainer>
                        <belowReportingThresholds>false</belowReportingThresholds>
                        <confidentialStorageLocs>false</confidentialStorageLocs>
                        <tradeSecret>false</tradeSecret>
                        <lastModified>2019-12-15</lastModified>
                        <storageLocations>
                            <storageLocation recordid="CLTR2022MJ1YM106CZXR">
                                <locationDescription>6101 Orr Rd, Charlotte, NC 28213</locationDescription>
                                <storageType>Can</storageType>
                                <pressure>Ambient pressure</pressure>
                                <temperature>Ambient temperature</temperature>
                                <amount unit="pounds">123</amount>
                            </storageLocation>
                        </storageLocations>
                    </chemical>
                </chemicals>
                <facilityIds>
                    <facilityId recordid="FDTR2022MJ1YFW067ZXL" type="D-U-N-S">
                        <id>N/A</id>
                    </facilityId>
                    <facilityId recordid="FDTR2022MJ1YFW068ZXM" type="NAICS">
                        <id>111920</id>
                        <description>Cotton Farming</description>
                    </facilityId>
                </facilityIds>
            </facility>
        </facilities>
        <contacts>
            <contact recordid="CTTR2022P5EF3C0002KT">
                <firstName>Wang</firstName>
                <lastName>Qian</lastName>
                <title>Manager</title>
                <email>Qian.Wang@utdallas.edu</email>
                <mailingAddress>
                    <street>537 Johansen Expy</street>
                    <city>Fairbanks</city>
                    <state>AK</state>
                    <zipcode>99701</zipcode>
                    <country>USA</country>
                </mailingAddress>
                <contactTypes>
                    <contactType>Owner / Operator</contactType>
                    <contactType>Emergency Contact</contactType>
                    <contactType>Tier II Information Contact</contactType>
                </contactTypes>
                <phones>
                    <phone recordid="PHTR2022P5EF3C0007MW">
                        <phoneNumber>907-451-9900</phoneNumber>
                        <phoneType>Mobile - Cell</phoneType>
                    </phone>
                    <phone recordid="PHTR2022P5EF3C0008MW">
                        <phoneNumber>907-451-9901</phoneNumber>
                        <phoneType>24-hour</phoneType>
                    </phone>
                </phones>
                <lastModified>2019-12-19</lastModified>
            </contact>
        </contacts>
    </dataset>
</epcraTier2Dataset>
```
</details>

<details>
  <summary>Eplan XML data</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<epcraTier2Dataset version="1.0.0" xmlns="https://cameo.noaa.gov/epcra_tier2/data_standard/v1">
    <dataset reportyear="2022">
        <facilities>
            <facility recordid="FATR2022S4ZKZP0001UP">
                <facilityName>Test Facility At North Carolina</facilityName>
                <streetAddress>
                    <street>6101 Orr Rd</street>
                    <city>Charlotte</city>
                    <state>NC</state>
                    <zipcode>28213</zipcode>
                </streetAddress>
                <mailingAddress>
                    <street/>
                    <city/>
                    <state/>
                    <zipcode/>
                    <country>USA</country>
                </mailingAddress>
                <county>Mecklenburg</county>
                <latLong>
                    <latitude>35.261563</latitude>
                    <longitude>-80.761277</longitude>
                </latLong>
                <sitePlanAttached>false</sitePlanAttached>
                <siteCoordAbbrevAttached>false</siteCoordAbbrevAttached>
                <dikeDescriptionAttached>false</dikeDescriptionAttached>
                <facilityInfoSameAsLastYear>false</facilityInfoSameAsLastYear>
                <nameAndTitleOfCertifier>Qian</nameAndTitleOfCertifier>
                <feesTotal/>
                <dateSigned>2024-04-01</dateSigned>
                <manned>true</manned>
                <maxNumOccupants>12</maxNumOccupants>
                <subjectToChemAccidentPrevention>false</subjectToChemAccidentPrevention>
                <subjectToEmergencyPlanning>false</subjectToEmergencyPlanning>
                <lastModified>2024-04-01</lastModified>
                <contactIds>
                    <contactId linkId="CKTR2022S4ZKZP0001U9">CTTR2022S4ZKZP0001U9</contactId>
                    <contactId linkId="CKTR2022S4ZKZP0002U9">CTTR2022S4ZKZP0002U9</contactId>
                    <contactId linkId="CKTR2022S4ZKZP0003U9">CTTR2022S4ZKZP0003U9</contactId>
                </contactIds>
                <chemicals>
                    <chemical recordid="CVTR2022S4ZKZP0001VD">
                        <chemName>METHACROLEIN DIACETATE</chemName>
                        <casNumber>10476956</casNumber>
                        <ehs>true</ehs>
                        <pure>true</pure>
                        <mixture>false</mixture>
                        <solid>false</solid>
                        <liquid>true</liquid>
                        <gas>false</gas>
                        <hazards>
                            <hazard>
                                <category>Explosive</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Flammable (gases, aerosols, liquids, or solids)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Oxidizer (liquid, solid or gas)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Self-reactive</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Pyrophoric (liquid or solid)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Pyrophoric Gas</category>
                                <value>true</value>
                            </hazard>
                            <hazard>
                                <category>Self-heating</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Organic peroxide</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Corrosive to metal</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Gas under pressure (compressed gas)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>In contact with water emits flammable gas</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Combustible Dust</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Acute toxicity (any route of exposure)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Skin corrosion or irritation</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Serious eye damage or eye irritation</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Respiratory or skin sensitization</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Germ cell mutagenicity</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Carcinogenicity</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Reproductive toxicity</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Specific target organ toxicity(single or repeated exposure)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Aspiration hazard</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Simple Asphyxiant</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Hazard Not Otherwise Classified</category>
                                <value>false</value>
                            </hazard>
                        </hazards>
                        <aveAmount>234.0</aveAmount>
                        <aveAmountCode>02</aveAmountCode>
                        <maxAmount>234.0</maxAmount>
                        <maxAmountCode>02</maxAmountCode>
                        <sameAsLastYear>false</sameAsLastYear>
                        <daysOnSite>11</daysOnSite>
                        <maxAmtLargestContainer>234.0</maxAmtLargestContainer>
                        <belowReportingThresholds>true</belowReportingThresholds>
                        <confidentialStorageLocs>false</confidentialStorageLocs>
                        <tradeSecret>false</tradeSecret>
                        <lastModified>2024-04-01</lastModified>
                        <storageLocations>
                            <storageLocation recordid="CLTR2022S4ZKZP0001VE">
                                <locationDescription>6101 Orr Rd, Charlotte, NC 28213</locationDescription>
                                <storageType>Can</storageType>
                                <pressure>Ambient pressure</pressure>
                                <temperature>Ambient temperature</temperature>
                                <amount unit="pounds">123.0</amount>
                            </storageLocation>
                        </storageLocations>
                    </chemical>
                </chemicals>
                <facilityIds>
                    <facilityId recordid="FDTR2022S4ZKZP0001VZ" type="NAICS">
                        <id>111920</id>
                        <description>Cotton Farming</description>
                    </facilityId>
                    <facilityId recordid="FDTR2022S4ZKZP0002VZ" type="D-U-N-S">
                        <id>N/A</id>
                        <description/>
                    </facilityId>
                </facilityIds>
            </facility>
        </facilities>
        <contacts>
            <contact recordid="CTTR2022S4ZKZP0002U9">
                <firstName>Wang</firstName>
                <lastName>Qian</lastName>
                <title>Manager</title>
                <email>Qian.Wang@utdallas.edu</email>
                <mailingAddress>
                    <street>537 Johansen Expy</street>
                    <city>Fairbanks</city>
                    <state>AK</state>
                    <zipcode>99701</zipcode>
                    <country>USA</country>
                </mailingAddress>
                <contactTypes>
                    <contactType>Owner / Operator</contactType>
                </contactTypes>
                <lastModified>2024-04-01</lastModified>
                <phones>
                    <phone recordid="PHTR2022S4ZKZP0004V4">
                        <phoneNumber>907-451-9901</phoneNumber>
                        <phoneType>24-hour</phoneType>
                    </phone>
                    <phone recordid="PHTR2022S4ZKZP0005V4">
                        <phoneNumber>907-451-9900</phoneNumber>
                        <phoneType>Mobile - Cell</phoneType>
                    </phone>
                </phones>
            </contact>
            <contact recordid="CTTR2022S4ZKZP0001U9">
                <firstName>Wang</firstName>
                <lastName>Qian</lastName>
                <title>Manager</title>
                <email>Qian.Wang@utdallas.edu</email>
                <mailingAddress>
                    <street>537 Johansen Expy</street>
                    <city>Fairbanks</city>
                    <state>AK</state>
                    <zipcode>99701</zipcode>
                    <country>USA</country>
                </mailingAddress>
                <contactTypes>
                    <contactType>Emergency Contact</contactType>
                </contactTypes>
                <lastModified>2024-04-01</lastModified>
                <phones>
                    <phone recordid="PHTR2022S4ZKZP0006V7">
                        <phoneNumber>907-451-9901</phoneNumber>
                        <phoneType>24-hour</phoneType>
                    </phone>
                    <phone recordid="PHTR2022S4ZKZP0007V8">
                        <phoneNumber>907-451-9900</phoneNumber>
                        <phoneType>Mobile - Cell</phoneType>
                    </phone>
                </phones>
            </contact>
            <contact recordid="CTTR2022S4ZKZP0003U9">
                <firstName>Wang</firstName>
                <lastName>Qian</lastName>
                <title>Manager</title>
                <email>Qian.Wang@utdallas.edu</email>
                <mailingAddress>
                    <street>537 Johansen Expy</street>
                    <city>Fairbanks</city>
                    <state>AK</state>
                    <zipcode>99701</zipcode>
                    <country>USA</country>
                </mailingAddress>
                <contactTypes>
                    <contactType>Tier II Information Contact</contactType>
                </contactTypes>
                <lastModified>2024-04-01</lastModified>
                <phones>
                    <phone recordid="PHTR2022S4ZKZP0008WA">
                        <phoneNumber>907-451-9901</phoneNumber>
                        <phoneType>24-hour</phoneType>
                    </phone>
                    <phone recordid="PHTR2022S4ZKZP0009WA">
                        <phoneNumber>907-451-9900</phoneNumber>
                        <phoneType>Mobile - Cell</phoneType>
                    </phone>
                </phones>
            </contact>
        </contacts>
    </dataset>
</epcraTier2Dataset>

```
</details>

<details>
  <summary>Tier2 XML Schema</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Created with Liquid Technologies Online Tools 1.0 (https://www.liquid-technologies.com) -->
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="epcraTier2Dataset">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="dataset">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element name="facilities">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="facility">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="facilityName" type="xs:string" />
                                                    <xs:element name="streetAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedShort" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" />
                                                                <xs:element name="city" />
                                                                <xs:element name="state" />
                                                                <xs:element name="zipcode" />
                                                                <xs:element name="country" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="county" type="xs:string" />
                                                    <xs:element name="fireDistrict" />
                                                    <xs:element name="latLong">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="latitude" type="xs:decimal" />
                                                                <xs:element name="longitude" type="xs:decimal" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="department" />
                                                    <xs:element name="notes" />
                                                    <xs:element name="sitePlanAttached" type="xs:boolean" />
                                                    <xs:element name="siteCoordAbbrevAttached" type="xs:boolean" />
                                                    <xs:element name="dikeDescriptionAttached" type="xs:boolean" />
                                                    <xs:element name="facilityInfoSameAsLastYear" type="xs:boolean" />
                                                    <xs:element name="nameAndTitleOfCertifier" type="xs:string" />
                                                    <xs:element name="dateSigned" type="xs:date" />
                                                    <xs:element name="feesTotal" />
                                                    <xs:element name="manned" type="xs:boolean" />
                                                    <xs:element name="maxNumOccupants" type="xs:unsignedByte" />
                                                    <xs:element name="subjectToChemAccidentPrevention" type="xs:boolean" />
                                                    <xs:element name="subjectToEmergencyPlanning" type="xs:boolean" />
                                                    <xs:element name="lastModified" type="xs:date" />
                                                    <xs:element name="contactIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="contactId">
                                                                    <xs:complexType>
                                                                        <xs:simpleContent>
                                                                            <xs:extension base="xs:string">
                                                                                <xs:attribute name="linkId" type="xs:string" use="required" />
                                                                            </xs:extension>
                                                                        </xs:simpleContent>
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="chemicals">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="chemical">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="chemName" type="xs:string" />
                                                                            <xs:element name="casNumber" type="xs:string" />
                                                                            <xs:element name="ehs" type="xs:boolean" />
                                                                            <xs:element name="pure" type="xs:boolean" />
                                                                            <xs:element name="mixture" type="xs:boolean" />
                                                                            <xs:element name="solid" type="xs:boolean" />
                                                                            <xs:element name="liquid" type="xs:boolean" />
                                                                            <xs:element name="gas" type="xs:boolean" />
                                                                            <xs:element name="hazards">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element maxOccurs="unbounded" name="hazard">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="category" type="xs:string" />
                                                                                                    <xs:element name="value" type="xs:boolean" />
                                                                                                </xs:sequence>
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                            <xs:element name="aveAmount" type="xs:unsignedByte" />
                                                                            <xs:element name="aveAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmount" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="sameAsLastYear" type="xs:boolean" />
                                                                            <xs:element name="daysOnSite" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmtLargestContainer" type="xs:unsignedByte" />
                                                                            <xs:element name="belowReportingThresholds" type="xs:boolean" />
                                                                            <xs:element name="confidentialStorageLocs" type="xs:boolean" />
                                                                            <xs:element name="tradeSecret" type="xs:boolean" />
                                                                            <xs:element name="lastModified" type="xs:date" />
                                                                            <xs:element name="storageLocations">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element name="storageLocation">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="locationDescription" type="xs:string" />
                                                                                                    <xs:element name="storageType" type="xs:string" />
                                                                                                    <xs:element name="pressure" type="xs:string" />
                                                                                                    <xs:element name="temperature" type="xs:string" />
                                                                                                    <xs:element name="amount">
                                                                                                        <xs:complexType>
                                                                                                            <xs:simpleContent>
                                                                                                                <xs:extension base="xs:unsignedByte">
                                                                                                                    <xs:attribute name="unit" type="xs:string" use="required" />
                                                                                                                </xs:extension>
                                                                                                            </xs:simpleContent>
                                                                                                        </xs:complexType>
                                                                                                    </xs:element>
                                                                                                </xs:sequence>
                                                                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="facilityIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="facilityId">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="id" type="xs:string" />
                                                                            <xs:element minOccurs="0" name="description" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                        <xs:attribute name="type" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                            <xs:element name="contacts">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="contact">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="firstName" type="xs:string" />
                                                    <xs:element name="lastName" type="xs:string" />
                                                    <xs:element name="title" type="xs:string" />
                                                    <xs:element name="email" type="xs:string" />
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedInt" />
                                                                <xs:element name="country" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="contactTypes">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="contactType" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="phones">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="phone">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="phoneNumber" type="xs:string" />
                                                                            <xs:element name="phoneType" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                        </xs:sequence>
                        <xs:attribute name="reportyear" type="xs:unsignedShort" use="required" />
                    </xs:complexType>
                </xs:element>
            </xs:sequence>
            <xs:attribute name="version" type="xs:string" use="required" />
        </xs:complexType>
    </xs:element>
</xs:schema>
```
</details>

<details>
  <summary>Eplan XML Schema</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Created with Liquid Technologies Online Tools 1.0 (https://www.liquid-technologies.com) -->
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="epcraTier2Dataset">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="dataset">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element name="facilities">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="facility">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="facilityName" type="xs:string" />
                                                    <xs:element name="streetAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedShort" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" />
                                                                <xs:element name="city" />
                                                                <xs:element name="state" />
                                                                <xs:element name="zipcode" />
                                                                <xs:element name="country" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="county" type="xs:string" />
                                                    <xs:element name="latLong">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="latitude" type="xs:decimal" />
                                                                <xs:element name="longitude" type="xs:decimal" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="sitePlanAttached" type="xs:boolean" />
                                                    <xs:element name="siteCoordAbbrevAttached" type="xs:boolean" />
                                                    <xs:element name="dikeDescriptionAttached" type="xs:boolean" />
                                                    <xs:element name="facilityInfoSameAsLastYear" type="xs:boolean" />
                                                    <xs:element name="nameAndTitleOfCertifier" type="xs:string" />
                                                    <xs:element name="feesTotal" />
                                                    <xs:element name="dateSigned" type="xs:date" />
                                                    <xs:element name="manned" type="xs:boolean" />
                                                    <xs:element name="maxNumOccupants" type="xs:unsignedByte" />
                                                    <xs:element name="subjectToChemAccidentPrevention" type="xs:boolean" />
                                                    <xs:element name="subjectToEmergencyPlanning" type="xs:boolean" />
                                                    <xs:element name="lastModified" type="xs:date" />
                                                    <xs:element name="contactIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="contactId">
                                                                    <xs:complexType>
                                                                        <xs:simpleContent>
                                                                            <xs:extension base="xs:string">
                                                                                <xs:attribute name="linkId" type="xs:string" use="required" />
                                                                            </xs:extension>
                                                                        </xs:simpleContent>
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="chemicals">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="chemical">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="chemName" type="xs:string" />
                                                                            <xs:element name="casNumber" type="xs:unsignedInt" />
                                                                            <xs:element name="ehs" type="xs:boolean" />
                                                                            <xs:element name="pure" type="xs:boolean" />
                                                                            <xs:element name="mixture" type="xs:boolean" />
                                                                            <xs:element name="solid" type="xs:boolean" />
                                                                            <xs:element name="liquid" type="xs:boolean" />
                                                                            <xs:element name="gas" type="xs:boolean" />
                                                                            <xs:element name="hazards">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element maxOccurs="unbounded" name="hazard">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="category" type="xs:string" />
                                                                                                    <xs:element name="value" type="xs:boolean" />
                                                                                                </xs:sequence>
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                            <xs:element name="aveAmount" type="xs:decimal" />
                                                                            <xs:element name="aveAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmount" type="xs:decimal" />
                                                                            <xs:element name="maxAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="sameAsLastYear" type="xs:boolean" />
                                                                            <xs:element name="daysOnSite" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmtLargestContainer" type="xs:decimal" />
                                                                            <xs:element name="belowReportingThresholds" type="xs:boolean" />
                                                                            <xs:element name="confidentialStorageLocs" type="xs:boolean" />
                                                                            <xs:element name="tradeSecret" type="xs:boolean" />
                                                                            <xs:element name="lastModified" type="xs:date" />
                                                                            <xs:element name="storageLocations">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element name="storageLocation">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="locationDescription" type="xs:string" />
                                                                                                    <xs:element name="storageType" type="xs:string" />
                                                                                                    <xs:element name="pressure" type="xs:string" />
                                                                                                    <xs:element name="temperature" type="xs:string" />
                                                                                                    <xs:element name="amount">
                                                                                                        <xs:complexType>
                                                                                                            <xs:simpleContent>
                                                                                                                <xs:extension base="xs:decimal">
                                                                                                                    <xs:attribute name="unit" type="xs:string" use="required" />
                                                                                                                </xs:extension>
                                                                                                            </xs:simpleContent>
                                                                                                        </xs:complexType>
                                                                                                    </xs:element>
                                                                                                </xs:sequence>
                                                                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="facilityIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="facilityId">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="id" type="xs:string" />
                                                                            <xs:element name="description" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                        <xs:attribute name="type" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                            <xs:element name="contacts">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element maxOccurs="unbounded" name="contact">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="firstName" type="xs:string" />
                                                    <xs:element name="lastName" type="xs:string" />
                                                    <xs:element name="title" type="xs:string" />
                                                    <xs:element name="email" type="xs:string" />
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedInt" />
                                                                <xs:element name="country" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="contactTypes">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="contactType" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                    <xs:element name="phones">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="phone">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="phoneNumber" type="xs:string" />
                                                                            <xs:element name="phoneType" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                        </xs:sequence>
                        <xs:attribute name="reportyear" type="xs:unsignedShort" use="required" />
                    </xs:complexType>
                </xs:element>
            </xs:sequence>
            <xs:attribute name="version" type="xs:string" use="required" />
        </xs:complexType>
    </xs:element>
</xs:schema>
```
</details>

<details>
  <summary>Schema Comparision output</summary>

```xml
<Element> complexType of tier2 is different from eplan for <Element name= epcraTier2Dataset>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =epcraTier2Dataset>
<Element> complexType of tier2 is different from eplan for <Element name= dataset>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =dataset>
<Element> complexType of tier2 is different from eplan for <Element name= contacts>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =contacts>
<Sequence> Tier2 has an Element maxOccurs as nullbut eplan has an Element maxOccurs as unbounded for <Element name =contact>
<Element> complexType of tier2 is different from eplan for <Element name= contact>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =contact>
<Element> complexType of tier2 is different from eplan for <Element name= contactTypes>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =contactTypes>
<Sequence> Tier2 has an Element maxOccurs as unboundedbut eplan has an Element maxOccurs as null for <Element name =contactType>
<Element> complexType of tier2 is different from eplan for <Element name= facilities>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =facilities>
<Element> complexType of tier2 is different from eplan for <Element name= facility>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =facility>
<ComplexType> Tier2 have an additional elements in <Sequence> :fireDistrict, department, notes
<Element> complexType of tier2 is different from eplan for <Element name= facilityIds>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =facilityIds>
<Element> complexType of tier2 is different from eplan for <Element name= facilityId>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =facilityId>
<Sequence> Tier2 has an Element minOccurs as 0but eplan has an Element minOccurs as null for <Element name =description>
<Element> complexType of tier2 is different from eplan for <Element name= chemicals>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =chemicals>
<Element> complexType of tier2 is different from eplan for <Element name= chemical>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =chemical>
<Element> complexType of tier2 is different from eplan for <Element name= storageLocations>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =storageLocations>
<Element> complexType of tier2 is different from eplan for <Element name= storageLocation>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =storageLocation>
<Element> complexType of tier2 is different from eplan for <Element name= amount>
<ComplexType> tier2 <simpleContent> schema differs from eplan for <Element name =amount>
<SimpleContent> Tier2 <Extension> differs from eplan
<SimpleContent> Tier2 has an <Extension base= xs:unsignedByte> but eplan has an <Extension base= xs:decimal>
<Sequence> Tier2 has an Element type as xs:unsignedByte but eplan has an Element type as xs:decimal for <Element name =maxAmtLargestContainer>
<Sequence> Tier2 has an Element type as xs:unsignedByte but eplan has an Element type as xs:decimal for <Element name =maxAmount>
<Sequence> Tier2 has an Element type as xs:unsignedByte but eplan has an Element type as xs:decimal for <Element name =aveAmount>
<Sequence> Tier2 has an Element type as xs:string but eplan has an Element type as xs:unsignedInt for <Element name =casNumber>
<Element> complexType of tier2 is different from eplan for <Element name= contactIds>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =contactIds>
<Sequence> Tier2 has an Element maxOccurs as nullbut eplan has an Element maxOccurs as unbounded for <Element name =contactId>
<Element> complexType of tier2 is different from eplan for <Element name= mailingAddress>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =mailingAddress>
<Sequence> Tier2 has an Element type as null but eplan has an Element type as xs:string for <Element name =country>

```

</details>

<details>
  <summary>XML Data Comparision output</summary>

```xml

<MailingAddress>: Country for tier2 is  but for eplan is USA
<Facility>: FireDistrict for tier2 is  but for eplan is null
<Facility>: Department for tier2 is  but for eplan is null
<Facility>: Notes for tier2 is  but for eplan is null
<Chemicals> tier2 doesn't have chemicals with CAS numbers: 10476956
<Chemicals> tier2 have additional chemicals with CAS numbers: 10476-95-6

```

</details>

# TEST-2(year-2023)

<details>
  <summary>Tier2 XML data</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<epcraTier2Dataset xmlns="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" version="1.0.0">
	<dataset reportyear="2023">
		<facilities>
			<facility recordid="FATR2023MJ1YFW066ZXK">
				<facilityName>Test Facility At North Carolina On Dec. 19,2023</facilityName>
				<streetAddress>
					<street>6101 Orr Rd</street>
					<city>Charlotte</city>
					<state>NC</state>
					<zipcode>28213</zipcode>
				</streetAddress>
				<mailingAddress>
					<street></street>
					<city></city>
					<state></state>
					<zipcode></zipcode>
					<country></country>
				</mailingAddress>
				<county>Mecklenburg</county>
				<fireDistrict>Asheville Sta 13:23456</fireDistrict>
				<latLong>
					<latitude>35.261563</latitude>
					<longitude>-80.761277</longitude>
				</latLong>
				<department>test department</department>
				<notes>test date for t2s 2023 on Dec. 19,2023</notes>
				<sitePlanAttached>false</sitePlanAttached>
				<siteCoordAbbrevAttached>false</siteCoordAbbrevAttached>
				<dikeDescriptionAttached>false</dikeDescriptionAttached>
				<facilityInfoSameAsLastYear>false</facilityInfoSameAsLastYear>
				<nameAndTitleOfCertifier>Qian</nameAndTitleOfCertifier>
				<dateSigned>2023-12-19</dateSigned>
				<feesTotal></feesTotal>
				<phone recordid="PHTR2023QAT88A001U0G">
					<phoneNumber>123456789</phoneNumber>
					<phoneType>24-hour</phoneType>
				</phone>
				<manned>true</manned>
				<maxNumOccupants>12</maxNumOccupants>
				<subjectToChemAccidentPrevention>false</subjectToChemAccidentPrevention>
				<subjectToEmergencyPlanning>false</subjectToEmergencyPlanning>
				<stateFields>
					<stateField required="false">
						<label>For EPCRA Section 302 Planners: Facility floor plans attached as a site plan</label>
						<t2sFieldname>State01Checkbox</t2sFieldname>
						<data>false</data>
					</stateField>
					<stateField required="false">
						<label>RCRA hazardous waste contingency plan and/or quick guide attached</label>
						<t2sFieldname>State02Checkbox</t2sFieldname>
						<data>false</data>
					</stateField>
					<stateField required="true">
						<label>Are you regulated under the Resource Conservation and Recovery Act (RCRA) as a generator of hazardous waste?</label>
						<t2sFieldname>State01Text</t2sFieldname>
						<data>No</data>
					</stateField>
					<stateField required="true">
						<label>Company Name</label>
						<t2sFieldname>State02Text</t2sFieldname>
						<data>Test Facility At North Carolina</data>
					</stateField>
					<stateField required="true">
						<label>Facility Type</label>
						<t2sFieldname>State03Text</t2sFieldname>
						<data>Agricultural (Industrial/Commercial)</data>
					</stateField>
					<stateField required="false">
						<label>Name of Nearest Hazardous Materials Response Team</label>
						<t2sFieldname>State05Text</t2sFieldname>
						<data>test nearest Hazardous Materials Response Team</data>
					</stateField>
					<stateField required="false">
						<label>24-Hour Phone Number for Team</label>
						<t2sFieldname>State06Text</t2sFieldname>
						<data>123456789</data>
					</stateField>
					<stateField required="false">
						<label>City Where Team is Located</label>
						<t2sFieldname>State07Text</t2sFieldname>
						<data>Test city</data>
					</stateField>
					<stateField required="false">
						<label>Is your facility deregistered?</label>
						<t2sFieldname>State08Text</t2sFieldname>
						<data>No</data>
					</stateField>
					<stateField required="false">
						<label>Are you regulated under the Department of Homeland Security CFATS program?</label>
						<t2sFieldname>State01Number</t2sFieldname>
						<data>0</data>
					</stateField>
					<stateField required="false">
						<label>Are you regulated under the EPA Risk Management Program (RMP)?</label>
						<t2sFieldname>State02Number</t2sFieldname>
						<data>0</data>
					</stateField>
					<stateField required="true">
						<label>Are you regulated under the OSHA Process Safety Management program?</label>
						<t2sFieldname>State03Number</t2sFieldname>
						<data>0</data>
					</stateField>
					<stateField required="true">
						<label>Are you regulated under the EPA Toxics Release Inventory (TRI) program?</label>
						<t2sFieldname>State04Number</t2sFieldname>
						<data>0</data>
					</stateField>
				</stateFields>
				<lastModified>2023-12-19</lastModified>
				<contactIds>
					<contactId linkId="CKTR2023MJ1YJU06AZXP">CTTR2023P5EF3C0002KT</contactId>
				</contactIds>
				<chemicals>
					<chemical recordid="CVTR2023MJ1YJX06BZXQ">
						<chemName>METHACROLEIN DIACETATE</chemName>
						<casNumber>10476-95-6</casNumber>
						<ehs>true</ehs>
						<pure>true</pure>
						<mixture>false</mixture>
						<solid>false</solid>
						<liquid>true</liquid>
						<gas>false</gas>
						<hazards>
							<hazard>
								<category>Explosive</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Flammable (gases, aerosols, liquids, or solids)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Oxidizer (liquid, solid or gas)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Self-reactive</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Pyrophoric (liquid or solid)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Pyrophoric Gas</category>
								<value>true</value>
							</hazard>
							<hazard>
								<category>Self-heating</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Organic peroxide</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Corrosive to metal</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Gas under pressure (compressed gas)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>In contact with water emits flammable gas</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Combustible Dust</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Acute toxicity (any route of exposure)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Skin corrosion or irritation</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Serious eye damage or eye irritation</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Respiratory or skin sensitization</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Germ cell mutagenicity</category>
								<value>true</value>
							</hazard>
							<hazard>
								<category>Carcinogenicity</category>
								<value>true</value>
							</hazard>
							<hazard>
								<category>Reproductive toxicity</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Specific target organ toxicity(single or repeated exposure)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Aspiration hazard</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Simple Asphyxiant</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Hazard Not Otherwise Classified</category>
								<value>false</value>
							</hazard>
						</hazards>
						<aveAmount>234</aveAmount>
						<aveAmountCode>02</aveAmountCode>
						<maxAmount>234</maxAmount>
						<maxAmountCode>02</maxAmountCode>
						<sameAsLastYear>false</sameAsLastYear>
						<daysOnSite>11</daysOnSite>
						<maxAmtLargestContainer>234</maxAmtLargestContainer>
						<belowReportingThresholds>false</belowReportingThresholds>
						<confidentialStorageLocs>false</confidentialStorageLocs>
						<tradeSecret>false</tradeSecret>
						<stateFields>
							<stateField required="false">
								<label>Ships via Highway</label>
								<t2sFieldname>State01Checkbox</t2sFieldname>
								<data>true</data>
							</stateField>
							<stateField required="false">
								<label>Ships via Rail</label>
								<t2sFieldname>State02Checkbox</t2sFieldname>
								<data>true</data>
							</stateField>
							<stateField required="false">
								<label>Ships via Ship or Barge</label>
								<t2sFieldname>State03Checkbox</t2sFieldname>
								<data>true</data>
							</stateField>
							<stateField required="false">
								<label>Ships via Other Shipment Mode</label>
								<t2sFieldname>State04Checkbox</t2sFieldname>
								<data>true</data>
							</stateField>
							<stateField required="false">
								<label>Truck Trailers Kept for Over 48 hours</label>
								<t2sFieldname>State01Text</t2sFieldname>
								<data>Yes</data>
							</stateField>
							<stateField required="false">
								<label>Rail Cars Kept for Over 48 hours</label>
								<t2sFieldname>State02Text</t2sFieldname>
								<data>Yes</data>
							</stateField>
							<stateField required="true">
								<label>Frequency of Shipments</label>
								<t2sFieldname>State03Text</t2sFieldname>
								<data>Monthly</data>
							</stateField>
						</stateFields>
						<lastModified>2023-12-19</lastModified>
						<storageLocations>
							<storageLocation recordid="CLTR2023MJ1YM106CZXR">
								<locationDescription>6101 Orr Rd, Charlotte, NC 28213</locationDescription>
								<storageType>Can</storageType>
								<pressure>Ambient pressure</pressure>
								<temperature>Ambient temperature</temperature>
								<amount unit="pounds">123</amount>
							</storageLocation>
						</storageLocations>
					</chemical>
				</chemicals>
				<facilityIds>
					<facilityId recordid="FDTR2023MJ1YFW067ZXL" type="D-U-N-S">
						<id>N/A</id>
						<description>test description</description>
					</facilityId>
					<facilityId recordid="FDTR2023MJ1YFW068ZXM" type="NAICS">
						<id>111920</id>
						<description>Cotton Farming</description>
					</facilityId>
				</facilityIds>
			</facility>
		</facilities>
		<contacts>
			<contact recordid="CTTR2023P5EF3C0002KT">
				<firstName>Wang</firstName>
				<lastName>Qian</lastName>
				<title>Manager</title>
				<email>Qian.Wang@utdallas.edu</email>
				<mailingAddress>
					<street>537 Johansen Expy</street>
					<city>Fairbanks</city>
					<state>AK</state>
					<zipcode>99701</zipcode>
					<country>USA</country>
				</mailingAddress>
				<contactTypes>
					<contactType>Owner / Operator</contactType>
					<contactType>Emergency Contact</contactType>
					<contactType>Tier II Information Contact</contactType>
				</contactTypes>
				<phones>
					<phone recordid="PHTR2023P5EF3C0007MW">
						<phoneNumber>907-451-9900</phoneNumber>
						<phoneType>Mobile - Cell</phoneType>
					</phone>
					<phone recordid="PHTR2023P5EF3C0008MW">
						<phoneNumber>907-451-9901</phoneNumber>
						<phoneType>24-hour</phoneType>
					</phone>
				</phones>
				<lastModified>2019-12-19</lastModified>
			</contact>
		</contacts>
	</dataset>
</epcraTier2Dataset>

```
</details>

<details>
  <summary>Eplan XML data</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<epcraTier2Dataset version="1.0.0" xmlns="https://cameo.noaa.gov/epcra_tier2/data_standard/v1">
    <dataset reportyear="2023">
        <facilities>
            <facility recordid="FATR2023SX830X00012C">
                <facilityName>Test Facility At North Carolina On Dec. 19,2023</facilityName>
                <streetAddress>
                    <street>6101 Orr Rd</street>
                    <city>Charlotte</city>
                    <state>NC</state>
                    <zipcode>28213</zipcode>
                </streetAddress>
                <mailingAddress>
                    <street/>
                    <city/>
                    <state/>
                    <zipcode/>
                    <country>USA</country>
                </mailingAddress>
                <county>Mecklenburg</county>
                <fireDistrict>Asheville Sta 13:23456</fireDistrict>
                <latLong>
                    <latitude>35.261563</latitude>
                    <longitude>-80.761277</longitude>
                </latLong>
                <department>test department</department>
                <notes>test date for t2s 2023 on Dec. 19,2023</notes>
                <sitePlanAttached>false</sitePlanAttached>
                <siteCoordAbbrevAttached>false</siteCoordAbbrevAttached>
                <dikeDescriptionAttached>false</dikeDescriptionAttached>
                <facilityInfoSameAsLastYear>false</facilityInfoSameAsLastYear>
                <nameAndTitleOfCertifier>Qian</nameAndTitleOfCertifier>
                <dateSigned>2023-12-19</dateSigned>
                <phone recordid="PHTR2023SX830X00012E">
                    <phoneNumber>123456789</phoneNumber>
                    <phoneType>24-hour</phoneType>
                </phone>
                <manned>true</manned>
                <maxNumOccupants>12</maxNumOccupants>
                <subjectToChemAccidentPrevention>false</subjectToChemAccidentPrevention>
                <subjectToEmergencyPlanning>false</subjectToEmergencyPlanning>
                <stateFields>
                    <stateField required="true">
                        <label>Company Name</label>
                        <t2sFieldname>State02Text</t2sFieldname>
                        <data>Test Facility At North Carolina</data>
                    </stateField>
                    <stateField required="true">
                        <label>Facility Type</label>
                        <t2sFieldname>State03Text</t2sFieldname>
                        <data>Agricultural (Industrial/Commercial)</data>
                    </stateField>
                    <stateField required="false">
                        <label>For EPCRA Section 302 Planners: Facility floor plans attached as a site plan</label>
                        <t2sFieldname>State01Checkbox</t2sFieldname>
                        <data>false</data>
                    </stateField>
                    <stateField required="false">
                        <label>Are you regulated under the Department of Homeland Security CFATS program?</label>
                        <t2sFieldname>State01Number</t2sFieldname>
                        <data>0</data>
                    </stateField>
                    <stateField required="true">
                        <label>Are you regulated under the EPA Risk Management Program (RMP)?</label>
                        <t2sFieldname>State02Number</t2sFieldname>
                        <data>0</data>
                    </stateField>
                    <stateField required="true">
                        <label>Are you regulated under the OSHA Process Safety Management program?</label>
                        <t2sFieldname>State03Number</t2sFieldname>
                        <data>0</data>
                    </stateField>
                    <stateField required="true">
                        <label>Are you regulated under the EPA Toxics Release Inventory (TRI) program?</label>
                        <t2sFieldname>State04Number</t2sFieldname>
                        <data>0</data>
                    </stateField>
                    <stateField required="true">
                        <label>Are you regulated under the Resource Conservation and Recovery Act (RCRA) as a generator of hazardous waste?</label>
                        <t2sFieldname>State01Text</t2sFieldname>
                        <data>No</data>
                    </stateField>
                    <stateField required="false">
                        <label>RCRA hazardous waste contingency plan and/or quick guide attached</label>
                        <t2sFieldname>State02Checkbox</t2sFieldname>
                        <data>false</data>
                    </stateField>
                    <stateField required="false">
                        <label>RCRA Site ID Number</label>
                        <t2sFieldname>State04Text</t2sFieldname>
                        <data/>
                    </stateField>
                    <stateField required="false">
                        <label>Name of Nearest Hazardous Materials Response Team</label>
                        <t2sFieldname>State05Text</t2sFieldname>
                        <data>test nearest Hazardous Materials Response Team</data>
                    </stateField>
                    <stateField required="false">
                        <label>24-Hour Phone Number for Team</label>
                        <t2sFieldname>State06Text</t2sFieldname>
                        <data>123456789</data>
                    </stateField>
                    <stateField required="false">
                        <label>City Where Team is Located </label>
                        <t2sFieldname>State07Text</t2sFieldname>
                        <data>Test city</data>
                    </stateField>
                    <stateField required="false">
                        <label>Is your facility deregistered?</label>
                        <t2sFieldname>State08Text</t2sFieldname>
                        <data>No</data>
                    </stateField>
                    <stateField required="false">
                        <label>Last Date All Hazardous Substances Were Onsite</label>
                        <t2sFieldname>State01Date</t2sFieldname>
                        <data/>
                    </stateField>
                </stateFields>
                <lastModified>2023-12-19</lastModified>
                <contactIds>
                    <contactId linkId="CKTR2023SX830X00012U">CTTR2023SX830X00012U</contactId>
                </contactIds>
                <chemicals>
                    <chemical recordid="CVTR2023SX830X00012X">
                        <chemName>METHACROLEIN DIACETATE</chemName>
                        <casNumber>10476956</casNumber>
                        <ehs>true</ehs>
                        <pure>true</pure>
                        <mixture>false</mixture>
                        <solid>false</solid>
                        <liquid>true</liquid>
                        <gas>false</gas>
                        <hazards>
                            <hazard>
                                <category>Explosive</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Flammable (gases, aerosols, liquids, or solids)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Oxidizer (liquid, solid or gas)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Self-reactive</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Pyrophoric (liquid or solid)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Pyrophoric Gas</category>
                                <value>true</value>
                            </hazard>
                            <hazard>
                                <category>Self-heating</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Organic peroxide</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Corrosive to metal</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Gas under pressure (compressed gas)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>In contact with water emits flammable gas</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Combustible Dust</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Acute toxicity (any route of exposure)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Skin corrosion or irritation</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Serious eye damage or eye irritation</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Respiratory or skin sensitization</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Germ cell mutagenicity</category>
                                <value>true</value>
                            </hazard>
                            <hazard>
                                <category>Carcinogenicity</category>
                                <value>true</value>
                            </hazard>
                            <hazard>
                                <category>Reproductive toxicity</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Specific target organ toxicity(single or repeated exposure)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Aspiration hazard</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Simple Asphyxiant</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Hazard Not Otherwise Classified</category>
                                <value>false</value>
                            </hazard>
                        </hazards>
                        <aveAmount>234.0</aveAmount>
                        <aveAmountCode>02</aveAmountCode>
                        <maxAmount>234.0</maxAmount>
                        <maxAmountCode>02</maxAmountCode>
                        <sameAsLastYear>false</sameAsLastYear>
                        <daysOnSite>11</daysOnSite>
                        <maxAmtLargestContainer>234.0</maxAmtLargestContainer>
                        <belowReportingThresholds>true</belowReportingThresholds>
                        <confidentialStorageLocs>false</confidentialStorageLocs>
                        <tradeSecret>false</tradeSecret>
                        <stateFields>
                            <stateField required="true">
                                <label>Frequency of Shipments</label>
                                <t2sFieldname>State03Text</t2sFieldname>
                                <data>Monthly</data>
                            </stateField>
                            <stateField required="true">
                                <label>Ships via Highway</label>
                                <t2sFieldname>State01Checkbox</t2sFieldname>
                                <data>true</data>
                            </stateField>
                            <stateField required="false">
                                <label>Truck Trailers Kept for Over 48 hours</label>
                                <t2sFieldname>State01Text</t2sFieldname>
                                <data>Yes</data>
                            </stateField>
                            <stateField required="true">
                                <label>Ships via Rail</label>
                                <t2sFieldname>State02Checkbox</t2sFieldname>
                                <data>true</data>
                            </stateField>
                            <stateField required="false">
                                <label>Rail Cars Kept for Over 48 hours</label>
                                <t2sFieldname>State02Text</t2sFieldname>
                                <data>Yes</data>
                            </stateField>
                            <stateField required="true">
                                <label>Ships via Ship or Barge</label>
                                <t2sFieldname>State03Checkbox</t2sFieldname>
                                <data>true</data>
                            </stateField>
                            <stateField required="true">
                                <label>Ships via Other Shipment Mode</label>
                                <t2sFieldname>State04Checkbox</t2sFieldname>
                                <data>true</data>
                            </stateField>
                        </stateFields>
                        <lastModified>2023-12-19</lastModified>
                        <storageLocations>
                            <storageLocation recordid="CLTR2023SX830X00012Z">
                                <locationDescription>6101 Orr Rd, Charlotte, NC 28213</locationDescription>
                                <storageType>Can</storageType>
                                <pressure>Ambient pressure</pressure>
                                <temperature>Ambient temperature</temperature>
                                <amount unit="pounds">123.0</amount>
                            </storageLocation>
                        </storageLocations>
                    </chemical>
                </chemicals>
                <facilityIds>
                    <facilityId recordid="FDTR2023SX830X000129" type="D-U-N-S">
                        <id>N/A</id>
                        <description>test description</description>
                    </facilityId>
                    <facilityId recordid="FDTR2023SX830X000229" type="NAICS">
                        <id>111920</id>
                        <description>Cotton Farming</description>
                    </facilityId>
                </facilityIds>
            </facility>
        </facilities>
        <contacts>
            <contact recordid="CTTR2023SX830X00012U">
                <firstName>Wang</firstName>
                <lastName>Qian</lastName>
                <title>Manager</title>
                <email>Qian.Wang@utdallas.edu</email>
                <mailingAddress>
                    <street>537 Johansen Expy</street>
                    <city>Fairbanks</city>
                    <state>AK</state>
                    <zipcode>99701</zipcode>
                    <country>USA</country>
                </mailingAddress>
                <contactTypes>
                    <contactType>Tier II Information Contact</contactType>
                    <contactType>Owner / Operator</contactType>
                    <contactType>Emergency Contact</contactType>
                </contactTypes>
                <lastModified>2023-12-19</lastModified>
                <phones>
                    <phone recordid="PHTR2023SX830X00023D">
                        <phoneNumber>907-451-9900</phoneNumber>
                        <phoneType>Mobile - Cell</phoneType>
                    </phone>
                    <phone recordid="PHTR2023SX830X00033D">
                        <phoneNumber>907-451-9901</phoneNumber>
                        <phoneType>24-hour</phoneType>
                    </phone>
                </phones>
            </contact>
        </contacts>
    </dataset>
</epcraTier2Dataset>

```
</details>

<details>
  <summary>Tier2 XML Schema</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Created with Liquid Technologies Online Tools 1.0 (https://www.liquid-technologies.com) -->
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="epcraTier2Dataset">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="dataset">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element name="facilities">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="facility">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="facilityName" type="xs:string" />
                                                    <xs:element name="streetAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedShort" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" />
                                                                <xs:element name="city" />
                                                                <xs:element name="state" />
                                                                <xs:element name="zipcode" />
                                                                <xs:element name="country" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="county" type="xs:string" />
                                                    <xs:element name="fireDistrict" type="xs:string" />
                                                    <xs:element name="latLong">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="latitude" type="xs:decimal" />
                                                                <xs:element name="longitude" type="xs:decimal" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="department" type="xs:string" />
                                                    <xs:element name="notes" type="xs:string" />
                                                    <xs:element name="sitePlanAttached" type="xs:boolean" />
                                                    <xs:element name="siteCoordAbbrevAttached" type="xs:boolean" />
                                                    <xs:element name="dikeDescriptionAttached" type="xs:boolean" />
                                                    <xs:element name="facilityInfoSameAsLastYear" type="xs:boolean" />
                                                    <xs:element name="nameAndTitleOfCertifier" type="xs:string" />
                                                    <xs:element name="dateSigned" type="xs:date" />
                                                    <xs:element name="feesTotal" />
                                                    <xs:element name="phone">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="phoneNumber" type="xs:unsignedInt" />
                                                                <xs:element name="phoneType" type="xs:string" />
                                                            </xs:sequence>
                                                            <xs:attribute name="recordid" type="xs:string" use="required" />
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="manned" type="xs:boolean" />
                                                    <xs:element name="maxNumOccupants" type="xs:unsignedByte" />
                                                    <xs:element name="subjectToChemAccidentPrevention" type="xs:boolean" />
                                                    <xs:element name="subjectToEmergencyPlanning" type="xs:boolean" />
                                                    <xs:element name="stateFields">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="stateField">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="label" type="xs:string" />
                                                                            <xs:element name="t2sFieldname" type="xs:string" />
                                                                            <xs:element name="data" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="required" type="xs:boolean" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                    <xs:element name="contactIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="contactId">
                                                                    <xs:complexType>
                                                                        <xs:simpleContent>
                                                                            <xs:extension base="xs:string">
                                                                                <xs:attribute name="linkId" type="xs:string" use="required" />
                                                                            </xs:extension>
                                                                        </xs:simpleContent>
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="chemicals">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="chemical">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="chemName" type="xs:string" />
                                                                            <xs:element name="casNumber" type="xs:string" />
                                                                            <xs:element name="ehs" type="xs:boolean" />
                                                                            <xs:element name="pure" type="xs:boolean" />
                                                                            <xs:element name="mixture" type="xs:boolean" />
                                                                            <xs:element name="solid" type="xs:boolean" />
                                                                            <xs:element name="liquid" type="xs:boolean" />
                                                                            <xs:element name="gas" type="xs:boolean" />
                                                                            <xs:element name="hazards">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element maxOccurs="unbounded" name="hazard">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="category" type="xs:string" />
                                                                                                    <xs:element name="value" type="xs:boolean" />
                                                                                                </xs:sequence>
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                            <xs:element name="aveAmount" type="xs:unsignedByte" />
                                                                            <xs:element name="aveAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmount" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="sameAsLastYear" type="xs:boolean" />
                                                                            <xs:element name="daysOnSite" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmtLargestContainer" type="xs:unsignedByte" />
                                                                            <xs:element name="belowReportingThresholds" type="xs:boolean" />
                                                                            <xs:element name="confidentialStorageLocs" type="xs:boolean" />
                                                                            <xs:element name="tradeSecret" type="xs:boolean" />
                                                                            <xs:element name="stateFields">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element maxOccurs="unbounded" name="stateField">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="label" type="xs:string" />
                                                                                                    <xs:element name="t2sFieldname" type="xs:string" />
                                                                                                    <xs:element name="data" type="xs:string" />
                                                                                                </xs:sequence>
                                                                                                <xs:attribute name="required" type="xs:boolean" use="required" />
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                            <xs:element name="lastModified" type="xs:date" />
                                                                            <xs:element name="storageLocations">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element name="storageLocation">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="locationDescription" type="xs:string" />
                                                                                                    <xs:element name="storageType" type="xs:string" />
                                                                                                    <xs:element name="pressure" type="xs:string" />
                                                                                                    <xs:element name="temperature" type="xs:string" />
                                                                                                    <xs:element name="amount">
                                                                                                        <xs:complexType>
                                                                                                            <xs:simpleContent>
                                                                                                                <xs:extension base="xs:unsignedByte">
                                                                                                                    <xs:attribute name="unit" type="xs:string" use="required" />
                                                                                                                </xs:extension>
                                                                                                            </xs:simpleContent>
                                                                                                        </xs:complexType>
                                                                                                    </xs:element>
                                                                                                </xs:sequence>
                                                                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="facilityIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="facilityId">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="id" type="xs:string" />
                                                                            <xs:element name="description" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                        <xs:attribute name="type" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                            <xs:element name="contacts">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="contact">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="firstName" type="xs:string" />
                                                    <xs:element name="lastName" type="xs:string" />
                                                    <xs:element name="title" type="xs:string" />
                                                    <xs:element name="email" type="xs:string" />
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedInt" />
                                                                <xs:element name="country" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="contactTypes">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="contactType" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="phones">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="phone">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="phoneNumber" type="xs:string" />
                                                                            <xs:element name="phoneType" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                        </xs:sequence>
                        <xs:attribute name="reportyear" type="xs:unsignedShort" use="required" />
                    </xs:complexType>
                </xs:element>
            </xs:sequence>
            <xs:attribute name="version" type="xs:string" use="required" />
        </xs:complexType>
    </xs:element>
</xs:schema>
```
</details>

<details>
  <summary>Eplan XML Schema</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Created with Liquid Technologies Online Tools 1.0 (https://www.liquid-technologies.com) -->
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="epcraTier2Dataset">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="dataset">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element name="facilities">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="facility">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="facilityName" type="xs:string" />
                                                    <xs:element name="streetAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedShort" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" />
                                                                <xs:element name="city" />
                                                                <xs:element name="state" />
                                                                <xs:element name="zipcode" />
                                                                <xs:element name="country" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="county" type="xs:string" />
                                                    <xs:element name="fireDistrict" type="xs:string" />
                                                    <xs:element name="latLong">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="latitude" type="xs:decimal" />
                                                                <xs:element name="longitude" type="xs:decimal" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="department" type="xs:string" />
                                                    <xs:element name="notes" type="xs:string" />
                                                    <xs:element name="sitePlanAttached" type="xs:boolean" />
                                                    <xs:element name="siteCoordAbbrevAttached" type="xs:boolean" />
                                                    <xs:element name="dikeDescriptionAttached" type="xs:boolean" />
                                                    <xs:element name="facilityInfoSameAsLastYear" type="xs:boolean" />
                                                    <xs:element name="nameAndTitleOfCertifier" type="xs:string" />
                                                    <xs:element name="dateSigned" type="xs:date" />
                                                    <xs:element name="phone">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="phoneNumber" type="xs:unsignedInt" />
                                                                <xs:element name="phoneType" type="xs:string" />
                                                            </xs:sequence>
                                                            <xs:attribute name="recordid" type="xs:string" use="required" />
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="manned" type="xs:boolean" />
                                                    <xs:element name="maxNumOccupants" type="xs:unsignedByte" />
                                                    <xs:element name="subjectToChemAccidentPrevention" type="xs:boolean" />
                                                    <xs:element name="subjectToEmergencyPlanning" type="xs:boolean" />
                                                    <xs:element name="stateFields">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="stateField">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="label" type="xs:string" />
                                                                            <xs:element name="t2sFieldname" type="xs:string" />
                                                                            <xs:element name="data" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="required" type="xs:boolean" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                    <xs:element name="contactIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="contactId">
                                                                    <xs:complexType>
                                                                        <xs:simpleContent>
                                                                            <xs:extension base="xs:string">
                                                                                <xs:attribute name="linkId" type="xs:string" use="required" />
                                                                            </xs:extension>
                                                                        </xs:simpleContent>
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="chemicals">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="chemical">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="chemName" type="xs:string" />
                                                                            <xs:element name="casNumber" type="xs:unsignedInt" />
                                                                            <xs:element name="ehs" type="xs:boolean" />
                                                                            <xs:element name="pure" type="xs:boolean" />
                                                                            <xs:element name="mixture" type="xs:boolean" />
                                                                            <xs:element name="solid" type="xs:boolean" />
                                                                            <xs:element name="liquid" type="xs:boolean" />
                                                                            <xs:element name="gas" type="xs:boolean" />
                                                                            <xs:element name="hazards">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element maxOccurs="unbounded" name="hazard">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="category" type="xs:string" />
                                                                                                    <xs:element name="value" type="xs:boolean" />
                                                                                                </xs:sequence>
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                            <xs:element name="aveAmount" type="xs:decimal" />
                                                                            <xs:element name="aveAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmount" type="xs:decimal" />
                                                                            <xs:element name="maxAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="sameAsLastYear" type="xs:boolean" />
                                                                            <xs:element name="daysOnSite" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmtLargestContainer" type="xs:decimal" />
                                                                            <xs:element name="belowReportingThresholds" type="xs:boolean" />
                                                                            <xs:element name="confidentialStorageLocs" type="xs:boolean" />
                                                                            <xs:element name="tradeSecret" type="xs:boolean" />
                                                                            <xs:element name="stateFields">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element maxOccurs="unbounded" name="stateField">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="label" type="xs:string" />
                                                                                                    <xs:element name="t2sFieldname" type="xs:string" />
                                                                                                    <xs:element name="data" type="xs:string" />
                                                                                                </xs:sequence>
                                                                                                <xs:attribute name="required" type="xs:boolean" use="required" />
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                            <xs:element name="lastModified" type="xs:date" />
                                                                            <xs:element name="storageLocations">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element name="storageLocation">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="locationDescription" type="xs:string" />
                                                                                                    <xs:element name="storageType" type="xs:string" />
                                                                                                    <xs:element name="pressure" type="xs:string" />
                                                                                                    <xs:element name="temperature" type="xs:string" />
                                                                                                    <xs:element name="amount">
                                                                                                        <xs:complexType>
                                                                                                            <xs:simpleContent>
                                                                                                                <xs:extension base="xs:decimal">
                                                                                                                    <xs:attribute name="unit" type="xs:string" use="required" />
                                                                                                                </xs:extension>
                                                                                                            </xs:simpleContent>
                                                                                                        </xs:complexType>
                                                                                                    </xs:element>
                                                                                                </xs:sequence>
                                                                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="facilityIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="facilityId">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="id" type="xs:string" />
                                                                            <xs:element name="description" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                        <xs:attribute name="type" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                            <xs:element name="contacts">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="contact">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="firstName" type="xs:string" />
                                                    <xs:element name="lastName" type="xs:string" />
                                                    <xs:element name="title" type="xs:string" />
                                                    <xs:element name="email" type="xs:string" />
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedInt" />
                                                                <xs:element name="country" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="contactTypes">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="contactType" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                    <xs:element name="phones">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="phone">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="phoneNumber" type="xs:string" />
                                                                            <xs:element name="phoneType" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                        </xs:sequence>
                        <xs:attribute name="reportyear" type="xs:unsignedShort" use="required" />
                    </xs:complexType>
                </xs:element>
            </xs:sequence>
            <xs:attribute name="version" type="xs:string" use="required" />
        </xs:complexType>
    </xs:element>
</xs:schema>
```
</details>

<details>
  <summary>Schema Comparision Output</summary>

```xml
<Element> complexType of tier2 is different from eplan for <Element name= epcraTier2Dataset>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =epcraTier2Dataset>
<Element> complexType of tier2 is different from eplan for <Element name= dataset>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =dataset>
<Element> complexType of tier2 is different from eplan for <Element name= facilities>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =facilities>
<Element> complexType of tier2 is different from eplan for <Element name= facility>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =facility>
<ComplexType> Tier2 have an additional elements in <Sequence> :feesTotal
<Element> complexType of tier2 is different from eplan for <Element name= chemicals>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =chemicals>
<Element> complexType of tier2 is different from eplan for <Element name= chemical>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =chemical>
<Element> complexType of tier2 is different from eplan for <Element name= storageLocations>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =storageLocations>
<Element> complexType of tier2 is different from eplan for <Element name= storageLocation>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =storageLocation>
<Element> complexType of tier2 is different from eplan for <Element name= amount>
<ComplexType> tier2 <simpleContent> schema differs from eplan for <Element name =amount>
<SimpleContent> Tier2 <Extension> differs from eplan
<SimpleContent> Tier2 has an <Extension base= xs:unsignedByte> but eplan has an <Extension base= xs:decimal>
<Sequence> Tier2 has an Element type as xs:unsignedByte but eplan has an Element type as xs:decimal for <Element name =maxAmtLargestContainer>
<Sequence> Tier2 has an Element type as xs:unsignedByte but eplan has an Element type as xs:decimal for <Element name =maxAmount>
<Sequence> Tier2 has an Element type as xs:unsignedByte but eplan has an Element type as xs:decimal for <Element name =aveAmount>
<Sequence> Tier2 has an Element type as xs:string but eplan has an Element type as xs:unsignedInt for <Element name =casNumber>
<Element> complexType of tier2 is different from eplan for <Element name= mailingAddress>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =mailingAddress>
<Sequence> Tier2 has an Element type as null but eplan has an Element type as xs:string for <Element name =country>

```
</details>

<details>
  <summary> XML Data Comparision Output </summary>

```xml
<MailingAddress>: Country for tier2 is  but for eplan is USA
<Facility>: FireDistrict for tier2 is  but for eplan is null
<Facility>: Department for tier2 is  but for eplan is null
<Facility>: Notes for tier2 is  but for eplan is null
<Chemicals> tier2 doesn't have chemicals with CAS numbers: 10476956
<Chemicals> tier2 have additional chemicals with CAS numbers: 10476-95-6

```
</details>

# TEST-3 (Year 2022 & 2023)

<details>
  <summary>Tier2 XML data</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<epcraTier2Dataset xmlns="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" version="1.0.0">
	<dataset reportyear="2022">
		<facilities>
			<facility recordid="FATR2022MJ1YFW066ZXK">
				<facilityName>Test Facility At North Carolina</facilityName>
				<streetAddress>
					<street>6101 Orr Rd</street>
					<city>Charlotte</city>
					<state>NC</state>
					<zipcode>28213</zipcode>
				</streetAddress>
				<mailingAddress>
					<street></street>
					<city></city>
					<state></state>
					<zipcode></zipcode>
					<country></country>
				</mailingAddress>
				<county>Mecklenburg</county>
				<fireDistrict></fireDistrict>
				<latLong>
					<latitude>35.261563</latitude>
					<longitude>-80.761277</longitude>
				</latLong>
				<department></department>
				<notes></notes>
				<sitePlanAttached>false</sitePlanAttached>
				<siteCoordAbbrevAttached>false</siteCoordAbbrevAttached>
				<dikeDescriptionAttached>false</dikeDescriptionAttached>
				<facilityInfoSameAsLastYear>false</facilityInfoSameAsLastYear>
				<nameAndTitleOfCertifier>Qian</nameAndTitleOfCertifier>
				<dateSigned>2023-01-02</dateSigned>
				<feesTotal></feesTotal>
				<manned>true</manned>
				<maxNumOccupants>12</maxNumOccupants>
				<subjectToChemAccidentPrevention>false</subjectToChemAccidentPrevention>
				<subjectToEmergencyPlanning>false</subjectToEmergencyPlanning>
				<lastModified>2024-04-01</lastModified>
				<contactIds>
					<contactId linkId="CKTR2022MJ1YJU06AZXP">CTTR2022P5EF3C0002KT</contactId>
				</contactIds>
				<chemicals>
					<chemical recordid="CVTR2022MJ1YJX06BZXQ">
						<chemName>METHACROLEIN DIACETATE</chemName>
						<casNumber>10476-95-6</casNumber>
						<ehs>true</ehs>
						<pure>true</pure>
						<mixture>false</mixture>
						<solid>false</solid>
						<liquid>true</liquid>
						<gas>false</gas>
						<hazards>
							<hazard>
								<category>Explosive</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Flammable (gases, aerosols, liquids, or solids)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Oxidizer (liquid, solid or gas)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Self-reactive</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Pyrophoric (liquid or solid)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Pyrophoric Gas</category>
								<value>true</value>
							</hazard>
							<hazard>
								<category>Self-heating</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Organic peroxide</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Corrosive to metal</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Gas under pressure (compressed gas)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>In contact with water emits flammable gas</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Combustible Dust</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Acute toxicity (any route of exposure)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Skin corrosion or irritation</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Serious eye damage or eye irritation</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Respiratory or skin sensitization</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Germ cell mutagenicity</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Carcinogenicity</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Reproductive toxicity</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Specific target organ toxicity(single or repeated exposure)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Aspiration hazard</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Simple Asphyxiant</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Hazard Not Otherwise Classified</category>
								<value>false</value>
							</hazard>
						</hazards>
						<aveAmount>234</aveAmount>
						<aveAmountCode>02</aveAmountCode>
						<maxAmount>234</maxAmount>
						<maxAmountCode>02</maxAmountCode>
						<sameAsLastYear>false</sameAsLastYear>
						<daysOnSite>11</daysOnSite>
						<maxAmtLargestContainer>234</maxAmtLargestContainer>
						<belowReportingThresholds>false</belowReportingThresholds>
						<confidentialStorageLocs>false</confidentialStorageLocs>
						<tradeSecret>false</tradeSecret>
						<lastModified>2019-12-15</lastModified>
						<storageLocations>
							<storageLocation recordid="CLTR2022MJ1YM106CZXR">
								<locationDescription>6101 Orr Rd, Charlotte, NC 28213</locationDescription>
								<storageType>Can</storageType>
								<pressure>Ambient pressure</pressure>
								<temperature>Ambient temperature</temperature>
								<amount unit="pounds">123</amount>
							</storageLocation>
						</storageLocations>
					</chemical>
				</chemicals>
				<facilityIds>
					<facilityId recordid="FDTR2022MJ1YFW067ZXL" type="D-U-N-S">
						<id>N/A</id>
					</facilityId>
					<facilityId recordid="FDTR2022MJ1YFW068ZXM" type="NAICS">
						<id>111920</id>
						<description>Cotton Farming</description>
					</facilityId>
				</facilityIds>
			</facility>
		</facilities>
		<contacts>
			<contact recordid="CTTR2022P5EF3C0002KT">
				<firstName>Wang</firstName>
				<lastName>Qian</lastName>
				<title>Manager</title>
				<email>Qian.Wang@utdallas.edu</email>
				<mailingAddress>
					<street>537 Johansen Expy</street>
					<city>Fairbanks</city>
					<state>AK</state>
					<zipcode>99701</zipcode>
					<country>USA</country>
				</mailingAddress>
				<contactTypes>
					<contactType>Owner / Operator</contactType>
					<contactType>Emergency Contact</contactType>
					<contactType>Tier II Information Contact</contactType>
				</contactTypes>
				<phones>
					<phone recordid="PHTR2022P5EF3C0007MW">
						<phoneNumber>907-451-9900</phoneNumber>
						<phoneType>Mobile - Cell</phoneType>
					</phone>
					<phone recordid="PHTR2022P5EF3C0008MW">
						<phoneNumber>907-451-9901</phoneNumber>
						<phoneType>24-hour</phoneType>
					</phone>
				</phones>
				<lastModified>2019-12-19</lastModified>
			</contact>
		</contacts>
	</dataset>
</epcraTier2Dataset>

```
</details>

<details>
  <summary>Eplan XML data</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<epcraTier2Dataset version="1.0.0" xmlns="https://cameo.noaa.gov/epcra_tier2/data_standard/v1">
    <dataset reportyear="2023">
        <facilities>
            <facility recordid="FATR2023SX830X00012C">
                <facilityName>Test Facility At North Carolina On Dec. 19,2023</facilityName>
                <streetAddress>
                    <street>6101 Orr Rd</street>
                    <city>Charlotte</city>
                    <state>NC</state>
                    <zipcode>28213</zipcode>
                </streetAddress>
                <mailingAddress>
                    <street/>
                    <city/>
                    <state/>
                    <zipcode/>
                    <country>USA</country>
                </mailingAddress>
                <county>Mecklenburg</county>
                <fireDistrict>Asheville Sta 13:23456</fireDistrict>
                <latLong>
                    <latitude>35.261563</latitude>
                    <longitude>-80.761277</longitude>
                </latLong>
                <department>test department</department>
                <notes>test date for t2s 2023 on Dec. 19,2023</notes>
                <sitePlanAttached>false</sitePlanAttached>
                <siteCoordAbbrevAttached>false</siteCoordAbbrevAttached>
                <dikeDescriptionAttached>false</dikeDescriptionAttached>
                <facilityInfoSameAsLastYear>false</facilityInfoSameAsLastYear>
                <nameAndTitleOfCertifier>Qian</nameAndTitleOfCertifier>
                <dateSigned>2023-12-19</dateSigned>
                <phone recordid="PHTR2023SX830X00012E">
                    <phoneNumber>123456789</phoneNumber>
                    <phoneType>24-hour</phoneType>
                </phone>
                <manned>true</manned>
                <maxNumOccupants>12</maxNumOccupants>
                <subjectToChemAccidentPrevention>false</subjectToChemAccidentPrevention>
                <subjectToEmergencyPlanning>false</subjectToEmergencyPlanning>
                <stateFields>
                    <stateField required="true">
                        <label>Company Name</label>
                        <t2sFieldname>State02Text</t2sFieldname>
                        <data>Test Facility At North Carolina</data>
                    </stateField>
                    <stateField required="true">
                        <label>Facility Type</label>
                        <t2sFieldname>State03Text</t2sFieldname>
                        <data>Agricultural (Industrial/Commercial)</data>
                    </stateField>
                    <stateField required="false">
                        <label>For EPCRA Section 302 Planners: Facility floor plans attached as a site plan</label>
                        <t2sFieldname>State01Checkbox</t2sFieldname>
                        <data>false</data>
                    </stateField>
                    <stateField required="false">
                        <label>Are you regulated under the Department of Homeland Security CFATS program?</label>
                        <t2sFieldname>State01Number</t2sFieldname>
                        <data>0</data>
                    </stateField>
                    <stateField required="true">
                        <label>Are you regulated under the EPA Risk Management Program (RMP)?</label>
                        <t2sFieldname>State02Number</t2sFieldname>
                        <data>0</data>
                    </stateField>
                    <stateField required="true">
                        <label>Are you regulated under the OSHA Process Safety Management program?</label>
                        <t2sFieldname>State03Number</t2sFieldname>
                        <data>0</data>
                    </stateField>
                    <stateField required="true">
                        <label>Are you regulated under the EPA Toxics Release Inventory (TRI) program?</label>
                        <t2sFieldname>State04Number</t2sFieldname>
                        <data>0</data>
                    </stateField>
                    <stateField required="true">
                        <label>Are you regulated under the Resource Conservation and Recovery Act (RCRA) as a generator of hazardous waste?</label>
                        <t2sFieldname>State01Text</t2sFieldname>
                        <data>No</data>
                    </stateField>
                    <stateField required="false">
                        <label>RCRA hazardous waste contingency plan and/or quick guide attached</label>
                        <t2sFieldname>State02Checkbox</t2sFieldname>
                        <data>false</data>
                    </stateField>
                    <stateField required="false">
                        <label>RCRA Site ID Number</label>
                        <t2sFieldname>State04Text</t2sFieldname>
                        <data/>
                    </stateField>
                    <stateField required="false">
                        <label>Name of Nearest Hazardous Materials Response Team</label>
                        <t2sFieldname>State05Text</t2sFieldname>
                        <data>test nearest Hazardous Materials Response Team</data>
                    </stateField>
                    <stateField required="false">
                        <label>24-Hour Phone Number for Team</label>
                        <t2sFieldname>State06Text</t2sFieldname>
                        <data>123456789</data>
                    </stateField>
                    <stateField required="false">
                        <label>City Where Team is Located </label>
                        <t2sFieldname>State07Text</t2sFieldname>
                        <data>Test city</data>
                    </stateField>
                    <stateField required="false">
                        <label>Is your facility deregistered?</label>
                        <t2sFieldname>State08Text</t2sFieldname>
                        <data>No</data>
                    </stateField>
                    <stateField required="false">
                        <label>Last Date All Hazardous Substances Were Onsite</label>
                        <t2sFieldname>State01Date</t2sFieldname>
                        <data/>
                    </stateField>
                </stateFields>
                <lastModified>2023-12-19</lastModified>
                <contactIds>
                    <contactId linkId="CKTR2023SX830X00012U">CTTR2023SX830X00012U</contactId>
                </contactIds>
                <chemicals>
                    <chemical recordid="CVTR2023SX830X00012X">
                        <chemName>METHACROLEIN DIACETATE</chemName>
                        <casNumber>10476956</casNumber>
                        <ehs>true</ehs>
                        <pure>true</pure>
                        <mixture>false</mixture>
                        <solid>false</solid>
                        <liquid>true</liquid>
                        <gas>false</gas>
                        <hazards>
                            <hazard>
                                <category>Explosive</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Flammable (gases, aerosols, liquids, or solids)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Oxidizer (liquid, solid or gas)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Self-reactive</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Pyrophoric (liquid or solid)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Pyrophoric Gas</category>
                                <value>true</value>
                            </hazard>
                            <hazard>
                                <category>Self-heating</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Organic peroxide</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Corrosive to metal</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Gas under pressure (compressed gas)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>In contact with water emits flammable gas</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Combustible Dust</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Acute toxicity (any route of exposure)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Skin corrosion or irritation</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Serious eye damage or eye irritation</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Respiratory or skin sensitization</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Germ cell mutagenicity</category>
                                <value>true</value>
                            </hazard>
                            <hazard>
                                <category>Carcinogenicity</category>
                                <value>true</value>
                            </hazard>
                            <hazard>
                                <category>Reproductive toxicity</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Specific target organ toxicity(single or repeated exposure)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Aspiration hazard</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Simple Asphyxiant</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Hazard Not Otherwise Classified</category>
                                <value>false</value>
                            </hazard>
                        </hazards>
                        <aveAmount>234.0</aveAmount>
                        <aveAmountCode>02</aveAmountCode>
                        <maxAmount>234.0</maxAmount>
                        <maxAmountCode>02</maxAmountCode>
                        <sameAsLastYear>false</sameAsLastYear>
                        <daysOnSite>11</daysOnSite>
                        <maxAmtLargestContainer>234.0</maxAmtLargestContainer>
                        <belowReportingThresholds>true</belowReportingThresholds>
                        <confidentialStorageLocs>false</confidentialStorageLocs>
                        <tradeSecret>false</tradeSecret>
                        <stateFields>
                            <stateField required="true">
                                <label>Frequency of Shipments</label>
                                <t2sFieldname>State03Text</t2sFieldname>
                                <data>Monthly</data>
                            </stateField>
                            <stateField required="true">
                                <label>Ships via Highway</label>
                                <t2sFieldname>State01Checkbox</t2sFieldname>
                                <data>true</data>
                            </stateField>
                            <stateField required="false">
                                <label>Truck Trailers Kept for Over 48 hours</label>
                                <t2sFieldname>State01Text</t2sFieldname>
                                <data>Yes</data>
                            </stateField>
                            <stateField required="true">
                                <label>Ships via Rail</label>
                                <t2sFieldname>State02Checkbox</t2sFieldname>
                                <data>true</data>
                            </stateField>
                            <stateField required="false">
                                <label>Rail Cars Kept for Over 48 hours</label>
                                <t2sFieldname>State02Text</t2sFieldname>
                                <data>Yes</data>
                            </stateField>
                            <stateField required="true">
                                <label>Ships via Ship or Barge</label>
                                <t2sFieldname>State03Checkbox</t2sFieldname>
                                <data>true</data>
                            </stateField>
                            <stateField required="true">
                                <label>Ships via Other Shipment Mode</label>
                                <t2sFieldname>State04Checkbox</t2sFieldname>
                                <data>true</data>
                            </stateField>
                        </stateFields>
                        <lastModified>2023-12-19</lastModified>
                        <storageLocations>
                            <storageLocation recordid="CLTR2023SX830X00012Z">
                                <locationDescription>6101 Orr Rd, Charlotte, NC 28213</locationDescription>
                                <storageType>Can</storageType>
                                <pressure>Ambient pressure</pressure>
                                <temperature>Ambient temperature</temperature>
                                <amount unit="pounds">123.0</amount>
                            </storageLocation>
                        </storageLocations>
                    </chemical>
                </chemicals>
                <facilityIds>
                    <facilityId recordid="FDTR2023SX830X000129" type="D-U-N-S">
                        <id>N/A</id>
                        <description>test description</description>
                    </facilityId>
                    <facilityId recordid="FDTR2023SX830X000229" type="NAICS">
                        <id>111920</id>
                        <description>Cotton Farming</description>
                    </facilityId>
                </facilityIds>
            </facility>
        </facilities>
        <contacts>
            <contact recordid="CTTR2023SX830X00012U">
                <firstName>Wang</firstName>
                <lastName>Qian</lastName>
                <title>Manager</title>
                <email>Qian.Wang@utdallas.edu</email>
                <mailingAddress>
                    <street>537 Johansen Expy</street>
                    <city>Fairbanks</city>
                    <state>AK</state>
                    <zipcode>99701</zipcode>
                    <country>USA</country>
                </mailingAddress>
                <contactTypes>
                    <contactType>Tier II Information Contact</contactType>
                    <contactType>Owner / Operator</contactType>
                    <contactType>Emergency Contact</contactType>
                </contactTypes>
                <lastModified>2023-12-19</lastModified>
                <phones>
                    <phone recordid="PHTR2023SX830X00023D">
                        <phoneNumber>907-451-9900</phoneNumber>
                        <phoneType>Mobile - Cell</phoneType>
                    </phone>
                    <phone recordid="PHTR2023SX830X00033D">
                        <phoneNumber>907-451-9901</phoneNumber>
                        <phoneType>24-hour</phoneType>
                    </phone>
                </phones>
            </contact>
        </contacts>
    </dataset>
</epcraTier2Dataset>

```
</details>

<details>
  <summary>Tier2 XML Schema</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Created with Liquid Technologies Online Tools 1.0 (https://www.liquid-technologies.com) -->
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="epcraTier2Dataset">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="dataset">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element name="facilities">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="facility">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="facilityName" type="xs:string" />
                                                    <xs:element name="streetAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedShort" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" />
                                                                <xs:element name="city" />
                                                                <xs:element name="state" />
                                                                <xs:element name="zipcode" />
                                                                <xs:element name="country" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="county" type="xs:string" />
                                                    <xs:element name="fireDistrict" />
                                                    <xs:element name="latLong">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="latitude" type="xs:decimal" />
                                                                <xs:element name="longitude" type="xs:decimal" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="department" />
                                                    <xs:element name="notes" />
                                                    <xs:element name="sitePlanAttached" type="xs:boolean" />
                                                    <xs:element name="siteCoordAbbrevAttached" type="xs:boolean" />
                                                    <xs:element name="dikeDescriptionAttached" type="xs:boolean" />
                                                    <xs:element name="facilityInfoSameAsLastYear" type="xs:boolean" />
                                                    <xs:element name="nameAndTitleOfCertifier" type="xs:string" />
                                                    <xs:element name="dateSigned" type="xs:date" />
                                                    <xs:element name="feesTotal" />
                                                    <xs:element name="manned" type="xs:boolean" />
                                                    <xs:element name="maxNumOccupants" type="xs:unsignedByte" />
                                                    <xs:element name="subjectToChemAccidentPrevention" type="xs:boolean" />
                                                    <xs:element name="subjectToEmergencyPlanning" type="xs:boolean" />
                                                    <xs:element name="lastModified" type="xs:date" />
                                                    <xs:element name="contactIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="contactId">
                                                                    <xs:complexType>
                                                                        <xs:simpleContent>
                                                                            <xs:extension base="xs:string">
                                                                                <xs:attribute name="linkId" type="xs:string" use="required" />
                                                                            </xs:extension>
                                                                        </xs:simpleContent>
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="chemicals">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="chemical">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="chemName" type="xs:string" />
                                                                            <xs:element name="casNumber" type="xs:string" />
                                                                            <xs:element name="ehs" type="xs:boolean" />
                                                                            <xs:element name="pure" type="xs:boolean" />
                                                                            <xs:element name="mixture" type="xs:boolean" />
                                                                            <xs:element name="solid" type="xs:boolean" />
                                                                            <xs:element name="liquid" type="xs:boolean" />
                                                                            <xs:element name="gas" type="xs:boolean" />
                                                                            <xs:element name="hazards">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element maxOccurs="unbounded" name="hazard">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="category" type="xs:string" />
                                                                                                    <xs:element name="value" type="xs:boolean" />
                                                                                                </xs:sequence>
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                            <xs:element name="aveAmount" type="xs:unsignedByte" />
                                                                            <xs:element name="aveAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmount" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="sameAsLastYear" type="xs:boolean" />
                                                                            <xs:element name="daysOnSite" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmtLargestContainer" type="xs:unsignedByte" />
                                                                            <xs:element name="belowReportingThresholds" type="xs:boolean" />
                                                                            <xs:element name="confidentialStorageLocs" type="xs:boolean" />
                                                                            <xs:element name="tradeSecret" type="xs:boolean" />
                                                                            <xs:element name="lastModified" type="xs:date" />
                                                                            <xs:element name="storageLocations">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element name="storageLocation">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="locationDescription" type="xs:string" />
                                                                                                    <xs:element name="storageType" type="xs:string" />
                                                                                                    <xs:element name="pressure" type="xs:string" />
                                                                                                    <xs:element name="temperature" type="xs:string" />
                                                                                                    <xs:element name="amount">
                                                                                                        <xs:complexType>
                                                                                                            <xs:simpleContent>
                                                                                                                <xs:extension base="xs:unsignedByte">
                                                                                                                    <xs:attribute name="unit" type="xs:string" use="required" />
                                                                                                                </xs:extension>
                                                                                                            </xs:simpleContent>
                                                                                                        </xs:complexType>
                                                                                                    </xs:element>
                                                                                                </xs:sequence>
                                                                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="facilityIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="facilityId">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="id" type="xs:string" />
                                                                            <xs:element minOccurs="0" name="description" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                        <xs:attribute name="type" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                            <xs:element name="contacts">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="contact">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="firstName" type="xs:string" />
                                                    <xs:element name="lastName" type="xs:string" />
                                                    <xs:element name="title" type="xs:string" />
                                                    <xs:element name="email" type="xs:string" />
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedInt" />
                                                                <xs:element name="country" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="contactTypes">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="contactType" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="phones">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="phone">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="phoneNumber" type="xs:string" />
                                                                            <xs:element name="phoneType" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                        </xs:sequence>
                        <xs:attribute name="reportyear" type="xs:unsignedShort" use="required" />
                    </xs:complexType>
                </xs:element>
            </xs:sequence>
            <xs:attribute name="version" type="xs:string" use="required" />
        </xs:complexType>
    </xs:element>
</xs:schema>

```
</details>

<details>
  <summary>Eplan XML Schema</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Created with Liquid Technologies Online Tools 1.0 (https://www.liquid-technologies.com) -->
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="epcraTier2Dataset">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="dataset">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element name="facilities">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="facility">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="facilityName" type="xs:string" />
                                                    <xs:element name="streetAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedShort" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" />
                                                                <xs:element name="city" />
                                                                <xs:element name="state" />
                                                                <xs:element name="zipcode" />
                                                                <xs:element name="country" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="county" type="xs:string" />
                                                    <xs:element name="fireDistrict" type="xs:string" />
                                                    <xs:element name="latLong">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="latitude" type="xs:decimal" />
                                                                <xs:element name="longitude" type="xs:decimal" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="department" type="xs:string" />
                                                    <xs:element name="notes" type="xs:string" />
                                                    <xs:element name="sitePlanAttached" type="xs:boolean" />
                                                    <xs:element name="siteCoordAbbrevAttached" type="xs:boolean" />
                                                    <xs:element name="dikeDescriptionAttached" type="xs:boolean" />
                                                    <xs:element name="facilityInfoSameAsLastYear" type="xs:boolean" />
                                                    <xs:element name="nameAndTitleOfCertifier" type="xs:string" />
                                                    <xs:element name="dateSigned" type="xs:date" />
                                                    <xs:element name="phone">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="phoneNumber" type="xs:unsignedInt" />
                                                                <xs:element name="phoneType" type="xs:string" />
                                                            </xs:sequence>
                                                            <xs:attribute name="recordid" type="xs:string" use="required" />
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="manned" type="xs:boolean" />
                                                    <xs:element name="maxNumOccupants" type="xs:unsignedByte" />
                                                    <xs:element name="subjectToChemAccidentPrevention" type="xs:boolean" />
                                                    <xs:element name="subjectToEmergencyPlanning" type="xs:boolean" />
                                                    <xs:element name="stateFields">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="stateField">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="label" type="xs:string" />
                                                                            <xs:element name="t2sFieldname" type="xs:string" />
                                                                            <xs:element name="data" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="required" type="xs:boolean" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                    <xs:element name="contactIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="contactId">
                                                                    <xs:complexType>
                                                                        <xs:simpleContent>
                                                                            <xs:extension base="xs:string">
                                                                                <xs:attribute name="linkId" type="xs:string" use="required" />
                                                                            </xs:extension>
                                                                        </xs:simpleContent>
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="chemicals">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="chemical">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="chemName" type="xs:string" />
                                                                            <xs:element name="casNumber" type="xs:unsignedInt" />
                                                                            <xs:element name="ehs" type="xs:boolean" />
                                                                            <xs:element name="pure" type="xs:boolean" />
                                                                            <xs:element name="mixture" type="xs:boolean" />
                                                                            <xs:element name="solid" type="xs:boolean" />
                                                                            <xs:element name="liquid" type="xs:boolean" />
                                                                            <xs:element name="gas" type="xs:boolean" />
                                                                            <xs:element name="hazards">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element maxOccurs="unbounded" name="hazard">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="category" type="xs:string" />
                                                                                                    <xs:element name="value" type="xs:boolean" />
                                                                                                </xs:sequence>
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                            <xs:element name="aveAmount" type="xs:decimal" />
                                                                            <xs:element name="aveAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmount" type="xs:decimal" />
                                                                            <xs:element name="maxAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="sameAsLastYear" type="xs:boolean" />
                                                                            <xs:element name="daysOnSite" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmtLargestContainer" type="xs:decimal" />
                                                                            <xs:element name="belowReportingThresholds" type="xs:boolean" />
                                                                            <xs:element name="confidentialStorageLocs" type="xs:boolean" />
                                                                            <xs:element name="tradeSecret" type="xs:boolean" />
                                                                            <xs:element name="stateFields">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element maxOccurs="unbounded" name="stateField">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="label" type="xs:string" />
                                                                                                    <xs:element name="t2sFieldname" type="xs:string" />
                                                                                                    <xs:element name="data" type="xs:string" />
                                                                                                </xs:sequence>
                                                                                                <xs:attribute name="required" type="xs:boolean" use="required" />
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                            <xs:element name="lastModified" type="xs:date" />
                                                                            <xs:element name="storageLocations">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element name="storageLocation">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="locationDescription" type="xs:string" />
                                                                                                    <xs:element name="storageType" type="xs:string" />
                                                                                                    <xs:element name="pressure" type="xs:string" />
                                                                                                    <xs:element name="temperature" type="xs:string" />
                                                                                                    <xs:element name="amount">
                                                                                                        <xs:complexType>
                                                                                                            <xs:simpleContent>
                                                                                                                <xs:extension base="xs:decimal">
                                                                                                                    <xs:attribute name="unit" type="xs:string" use="required" />
                                                                                                                </xs:extension>
                                                                                                            </xs:simpleContent>
                                                                                                        </xs:complexType>
                                                                                                    </xs:element>
                                                                                                </xs:sequence>
                                                                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="facilityIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="facilityId">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="id" type="xs:string" />
                                                                            <xs:element name="description" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                        <xs:attribute name="type" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                            <xs:element name="contacts">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="contact">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="firstName" type="xs:string" />
                                                    <xs:element name="lastName" type="xs:string" />
                                                    <xs:element name="title" type="xs:string" />
                                                    <xs:element name="email" type="xs:string" />
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedInt" />
                                                                <xs:element name="country" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="contactTypes">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="contactType" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                    <xs:element name="phones">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="phone">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="phoneNumber" type="xs:string" />
                                                                            <xs:element name="phoneType" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                        </xs:sequence>
                        <xs:attribute name="reportyear" type="xs:unsignedShort" use="required" />
                    </xs:complexType>
                </xs:element>
            </xs:sequence>
            <xs:attribute name="version" type="xs:string" use="required" />
        </xs:complexType>
    </xs:element>
</xs:schema>

```
</details>

<details>
  <summary>Schema Comparision Output</summary>

```xml
<Element> complexType of tier2 is different from eplan for <Element name= epcraTier2Dataset>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =epcraTier2Dataset>
<Element> complexType of tier2 is different from eplan for <Element name= dataset>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =dataset>
<Element> complexType of tier2 is different from eplan for <Element name= facilities>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =facilities>
<Element> complexType of tier2 is different from eplan for <Element name= facility>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =facility>
<ComplexType> Tier2 have an additional elements in <Sequence> :feesTotal
<ComplexType> Tier2 doesn't have an elements in <Sequence> :phone, stateFields
<Element> complexType of tier2 is different from eplan for <Element name= facilityIds>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =facilityIds>
<Element> complexType of tier2 is different from eplan for <Element name= facilityId>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =facilityId>
<Sequence> Tier2 has an Element minOccurs as 0but eplan has an Element minOccurs as null for <Element name =description>
<Element> complexType of tier2 is different from eplan for <Element name= chemicals>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =chemicals>
<Element> complexType of tier2 is different from eplan for <Element name= chemical>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =chemical>
<ComplexType> Tier2 doesn't have an elements in <Sequence> :stateFields
<Element> complexType of tier2 is different from eplan for <Element name= storageLocations>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =storageLocations>
<Element> complexType of tier2 is different from eplan for <Element name= storageLocation>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =storageLocation>
<Element> complexType of tier2 is different from eplan for <Element name= amount>
<ComplexType> tier2 <simpleContent> schema differs from eplan for <Element name =amount>
<SimpleContent> Tier2 <Extension> differs from eplan
<SimpleContent> Tier2 has an <Extension base= xs:unsignedByte> but eplan has an <Extension base= xs:decimal>
<Sequence> Tier2 has an Element type as xs:unsignedByte but eplan has an Element type as xs:decimal for <Element name =maxAmtLargestContainer>
<Sequence> Tier2 has an Element type as xs:unsignedByte but eplan has an Element type as xs:decimal for <Element name =maxAmount>
<Sequence> Tier2 has an Element type as xs:unsignedByte but eplan has an Element type as xs:decimal for <Element name =aveAmount>
<Sequence> Tier2 has an Element type as xs:string but eplan has an Element type as xs:unsignedInt for <Element name =casNumber>
<Sequence> Tier2 has an Element type as null but eplan has an Element type as xs:string for <Element name =notes>
<Sequence> Tier2 has an Element type as null but eplan has an Element type as xs:string for <Element name =department>
<Sequence> Tier2 has an Element type as null but eplan has an Element type as xs:string for <Element name =fireDistrict>
<Element> complexType of tier2 is different from eplan for <Element name= mailingAddress>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =mailingAddress>
<Sequence> Tier2 has an Element type as null but eplan has an Element type as xs:string for <Element name =country>

```
</details>

<details>
  <summary>XML Data Comparision Output</summary>

```xml
<Facilities> tier2 doesn't have facility names:Test Facility At North Carolina On Dec. 19,2023
<Facilities> tier2 have additional facility names: Test Facility At North Carolina
<Dataset>: Reportyear for tier2 is 2022 but for eplan is 2023

```
</details>

# TEST-4(Converting 2023 XML Data to 2022 XML Data):

<details>
  <summary>Tier2 XML data (year-2023)</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<epcraTier2Dataset xmlns="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" version="1.0.0">
	<dataset reportyear="2023">
		<facilities>
			<facility recordid="FATR2023MJ1YFW066ZXK">
				<facilityName>Test Facility At North Carolina On Dec. 19,2023</facilityName>
				<streetAddress>
					<street>6101 Orr Rd</street>
					<city>Charlotte</city>
					<state>NC</state>
					<zipcode>28213</zipcode>
				</streetAddress>
				<mailingAddress>
					<street></street>
					<city></city>
					<state></state>
					<zipcode></zipcode>
					<country></country>
				</mailingAddress>
				<county>Mecklenburg</county>
				<fireDistrict>Asheville Sta 13:23456</fireDistrict>
				<latLong>
					<latitude>35.261563</latitude>
					<longitude>-80.761277</longitude>
				</latLong>
				<department>test department</department>
				<notes>test date for t2s 2023 on Dec. 19,2023</notes>
				<sitePlanAttached>false</sitePlanAttached>
				<siteCoordAbbrevAttached>false</siteCoordAbbrevAttached>
				<dikeDescriptionAttached>false</dikeDescriptionAttached>
				<facilityInfoSameAsLastYear>false</facilityInfoSameAsLastYear>
				<nameAndTitleOfCertifier>Qian</nameAndTitleOfCertifier>
				<dateSigned>2023-12-19</dateSigned>
				<feesTotal></feesTotal>
				<phone recordid="PHTR2023QAT88A001U0G">
					<phoneNumber>123456789</phoneNumber>
					<phoneType>24-hour</phoneType>
				</phone>
				<manned>true</manned>
				<maxNumOccupants>12</maxNumOccupants>
				<subjectToChemAccidentPrevention>false</subjectToChemAccidentPrevention>
				<subjectToEmergencyPlanning>false</subjectToEmergencyPlanning>
				<stateFields>
					<stateField required="false">
						<label>For EPCRA Section 302 Planners: Facility floor plans attached as a site plan</label>
						<t2sFieldname>State01Checkbox</t2sFieldname>
						<data>false</data>
					</stateField>
					<stateField required="false">
						<label>RCRA hazardous waste contingency plan and/or quick guide attached</label>
						<t2sFieldname>State02Checkbox</t2sFieldname>
						<data>false</data>
					</stateField>
					<stateField required="true">
						<label>Are you regulated under the Resource Conservation and Recovery Act (RCRA) as a generator of hazardous waste?</label>
						<t2sFieldname>State01Text</t2sFieldname>
						<data>No</data>
					</stateField>
					<stateField required="true">
						<label>Company Name</label>
						<t2sFieldname>State02Text</t2sFieldname>
						<data>Test Facility At North Carolina</data>
					</stateField>
					<stateField required="true">
						<label>Facility Type</label>
						<t2sFieldname>State03Text</t2sFieldname>
						<data>Agricultural (Industrial/Commercial)</data>
					</stateField>
					<stateField required="false">
						<label>Name of Nearest Hazardous Materials Response Team</label>
						<t2sFieldname>State05Text</t2sFieldname>
						<data>test nearest Hazardous Materials Response Team</data>
					</stateField>
					<stateField required="false">
						<label>24-Hour Phone Number for Team</label>
						<t2sFieldname>State06Text</t2sFieldname>
						<data>123456789</data>
					</stateField>
					<stateField required="false">
						<label>City Where Team is Located</label>
						<t2sFieldname>State07Text</t2sFieldname>
						<data>Test city</data>
					</stateField>
					<stateField required="false">
						<label>Is your facility deregistered?</label>
						<t2sFieldname>State08Text</t2sFieldname>
						<data>No</data>
					</stateField>
					<stateField required="false">
						<label>Are you regulated under the Department of Homeland Security CFATS program?</label>
						<t2sFieldname>State01Number</t2sFieldname>
						<data>0</data>
					</stateField>
					<stateField required="false">
						<label>Are you regulated under the EPA Risk Management Program (RMP)?</label>
						<t2sFieldname>State02Number</t2sFieldname>
						<data>0</data>
					</stateField>
					<stateField required="true">
						<label>Are you regulated under the OSHA Process Safety Management program?</label>
						<t2sFieldname>State03Number</t2sFieldname>
						<data>0</data>
					</stateField>
					<stateField required="true">
						<label>Are you regulated under the EPA Toxics Release Inventory (TRI) program?</label>
						<t2sFieldname>State04Number</t2sFieldname>
						<data>0</data>
					</stateField>
				</stateFields>
				<lastModified>2023-12-19</lastModified>
				<contactIds>
					<contactId linkId="CKTR2023MJ1YJU06AZXP">CTTR2023P5EF3C0002KT</contactId>
				</contactIds>
				<chemicals>
					<chemical recordid="CVTR2023MJ1YJX06BZXQ">
						<chemName>METHACROLEIN DIACETATE</chemName>
						<casNumber>10476-95-6</casNumber>
						<ehs>true</ehs>
						<pure>true</pure>
						<mixture>false</mixture>
						<solid>false</solid>
						<liquid>true</liquid>
						<gas>false</gas>
						<hazards>
							<hazard>
								<category>Explosive</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Flammable (gases, aerosols, liquids, or solids)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Oxidizer (liquid, solid or gas)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Self-reactive</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Pyrophoric (liquid or solid)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Pyrophoric Gas</category>
								<value>true</value>
							</hazard>
							<hazard>
								<category>Self-heating</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Organic peroxide</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Corrosive to metal</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Gas under pressure (compressed gas)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>In contact with water emits flammable gas</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Combustible Dust</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Acute toxicity (any route of exposure)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Skin corrosion or irritation</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Serious eye damage or eye irritation</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Respiratory or skin sensitization</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Germ cell mutagenicity</category>
								<value>true</value>
							</hazard>
							<hazard>
								<category>Carcinogenicity</category>
								<value>true</value>
							</hazard>
							<hazard>
								<category>Reproductive toxicity</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Specific target organ toxicity(single or repeated exposure)</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Aspiration hazard</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Simple Asphyxiant</category>
								<value>false</value>
							</hazard>
							<hazard>
								<category>Hazard Not Otherwise Classified</category>
								<value>false</value>
							</hazard>
						</hazards>
						<aveAmount>234</aveAmount>
						<aveAmountCode>02</aveAmountCode>
						<maxAmount>234</maxAmount>
						<maxAmountCode>02</maxAmountCode>
						<sameAsLastYear>false</sameAsLastYear>
						<daysOnSite>11</daysOnSite>
						<maxAmtLargestContainer>234</maxAmtLargestContainer>
						<belowReportingThresholds>false</belowReportingThresholds>
						<confidentialStorageLocs>false</confidentialStorageLocs>
						<tradeSecret>false</tradeSecret>
						<stateFields>
							<stateField required="false">
								<label>Ships via Highway</label>
								<t2sFieldname>State01Checkbox</t2sFieldname>
								<data>true</data>
							</stateField>
							<stateField required="false">
								<label>Ships via Rail</label>
								<t2sFieldname>State02Checkbox</t2sFieldname>
								<data>true</data>
							</stateField>
							<stateField required="false">
								<label>Ships via Ship or Barge</label>
								<t2sFieldname>State03Checkbox</t2sFieldname>
								<data>true</data>
							</stateField>
							<stateField required="false">
								<label>Ships via Other Shipment Mode</label>
								<t2sFieldname>State04Checkbox</t2sFieldname>
								<data>true</data>
							</stateField>
							<stateField required="false">
								<label>Truck Trailers Kept for Over 48 hours</label>
								<t2sFieldname>State01Text</t2sFieldname>
								<data>Yes</data>
							</stateField>
							<stateField required="false">
								<label>Rail Cars Kept for Over 48 hours</label>
								<t2sFieldname>State02Text</t2sFieldname>
								<data>Yes</data>
							</stateField>
							<stateField required="true">
								<label>Frequency of Shipments</label>
								<t2sFieldname>State03Text</t2sFieldname>
								<data>Monthly</data>
							</stateField>
						</stateFields>
						<lastModified>2023-12-19</lastModified>
						<storageLocations>
							<storageLocation recordid="CLTR2023MJ1YM106CZXR">
								<locationDescription>6101 Orr Rd, Charlotte, NC 28213</locationDescription>
								<storageType>Can</storageType>
								<pressure>Ambient pressure</pressure>
								<temperature>Ambient temperature</temperature>
								<amount unit="pounds">123</amount>
							</storageLocation>
						</storageLocations>
					</chemical>
				</chemicals>
				<facilityIds>
					<facilityId recordid="FDTR2023MJ1YFW067ZXL" type="D-U-N-S">
						<id>N/A</id>
						<description>test description</description>
					</facilityId>
					<facilityId recordid="FDTR2023MJ1YFW068ZXM" type="NAICS">
						<id>111920</id>
						<description>Cotton Farming</description>
					</facilityId>
				</facilityIds>
			</facility>
		</facilities>
		<contacts>
			<contact recordid="CTTR2023P5EF3C0002KT">
				<firstName>Wang</firstName>
				<lastName>Qian</lastName>
				<title>Manager</title>
				<email>Qian.Wang@utdallas.edu</email>
				<mailingAddress>
					<street>537 Johansen Expy</street>
					<city>Fairbanks</city>
					<state>AK</state>
					<zipcode>99701</zipcode>
					<country>USA</country>
				</mailingAddress>
				<contactTypes>
					<contactType>Owner / Operator</contactType>
					<contactType>Emergency Contact</contactType>
					<contactType>Tier II Information Contact</contactType>
				</contactTypes>
				<phones>
					<phone recordid="PHTR2023P5EF3C0007MW">
						<phoneNumber>907-451-9900</phoneNumber>
						<phoneType>Mobile - Cell</phoneType>
					</phone>
					<phone recordid="PHTR2023P5EF3C0008MW">
						<phoneNumber>907-451-9901</phoneNumber>
						<phoneType>24-hour</phoneType>
					</phone>
				</phones>
				<lastModified>2019-12-19</lastModified>
			</contact>
		</contacts>
	</dataset>
</epcraTier2Dataset>


```
</details>

<details>
  <summary>Tier2 XML data converted to year 2022</summary>

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<epcraTier2Dataset xmlns="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" version="1.0.0">
    <dataset reportyear="2022">
        <facilities>
            <facility recordid="FATR2023MJ1YFW066ZXK">
                <facilityName>Test Facility At North Carolina On Dec. 19,2023</facilityName>
                <streetAddress>
                    <street>6101 Orr Rd</street>
                    <city>Charlotte</city>
                    <state>NC</state>
                    <zipcode>28213</zipcode>
                </streetAddress>
                <mailingAddress>
                    <street/>
                    <city/>
                    <state/>
                    <zipcode/>
                    <country/>
                </mailingAddress>
                <county>Mecklenburg</county>
                <fireDistrict>Asheville Sta 13:23456</fireDistrict>
                <latLong>
                    <latitude>35.261563</latitude>
                    <longitude>-80.761277</longitude>
                </latLong>
                <department>test department</department>
                <notes>test date for t2s 2023 on Dec. 19,2023</notes>
                <sitePlanAttached>false</sitePlanAttached>
                <siteCoordAbbrevAttached>false</siteCoordAbbrevAttached>
                <dikeDescriptionAttached>false</dikeDescriptionAttached>
                <facilityInfoSameAsLastYear>false</facilityInfoSameAsLastYear>
                <nameAndTitleOfCertifier>Qian</nameAndTitleOfCertifier>
                <dateSigned>2023-12-19</dateSigned>
                <feesTotal>0.0</feesTotal>
                <manned>true</manned>
                <maxNumOccupants>12</maxNumOccupants>
                <subjectToChemAccidentPrevention>false</subjectToChemAccidentPrevention>
                <subjectToEmergencyPlanning>false</subjectToEmergencyPlanning>
                <stateFields>
                    <stateField required="false">
                        <label>For EPCRA Section 302 Planners: Facility floor plans attached as a site plan</label>
                        <t2sFieldname>State01Checkbox</t2sFieldname>
                        <data>false</data>
                    </stateField>
                    <stateField required="false">
                        <label>RCRA hazardous waste contingency plan and/or quick guide attached</label>
                        <t2sFieldname>State02Checkbox</t2sFieldname>
                        <data>false</data>
                    </stateField>
                    <stateField required="true">
                        <label>Are you regulated under the Resource Conservation and Recovery Act (RCRA) as a generator of hazardous waste?</label>
                        <t2sFieldname>State01Text</t2sFieldname>
                        <data>No</data>
                    </stateField>
                    <stateField required="true">
                        <label>Company Name</label>
                        <t2sFieldname>State02Text</t2sFieldname>
                        <data>Test Facility At North Carolina</data>
                    </stateField>
                    <stateField required="true">
                        <label>Facility Type</label>
                        <t2sFieldname>State03Text</t2sFieldname>
                        <data>Agricultural (Industrial/Commercial)</data>
                    </stateField>
                    <stateField required="false">
                        <label>Name of Nearest Hazardous Materials Response Team</label>
                        <t2sFieldname>State05Text</t2sFieldname>
                        <data>test nearest Hazardous Materials Response Team</data>
                    </stateField>
                    <stateField required="false">
                        <label>24-Hour Phone Number for Team</label>
                        <t2sFieldname>State06Text</t2sFieldname>
                        <data>123456789</data>
                    </stateField>
                    <stateField required="false">
                        <label>City Where Team is Located</label>
                        <t2sFieldname>State07Text</t2sFieldname>
                        <data>Test city</data>
                    </stateField>
                    <stateField required="false">
                        <label>Is your facility deregistered?</label>
                        <t2sFieldname>State08Text</t2sFieldname>
                        <data>No</data>
                    </stateField>
                    <stateField required="false">
                        <label>Are you regulated under the Department of Homeland Security CFATS program?</label>
                        <t2sFieldname>State01Number</t2sFieldname>
                        <data>0</data>
                    </stateField>
                    <stateField required="false">
                        <label>Are you regulated under the EPA Risk Management Program (RMP)?</label>
                        <t2sFieldname>State02Number</t2sFieldname>
                        <data>0</data>
                    </stateField>
                    <stateField required="true">
                        <label>Are you regulated under the OSHA Process Safety Management program?</label>
                        <t2sFieldname>State03Number</t2sFieldname>
                        <data>0</data>
                    </stateField>
                    <stateField required="true">
                        <label>Are you regulated under the EPA Toxics Release Inventory (TRI) program?</label>
                        <t2sFieldname>State04Number</t2sFieldname>
                        <data>0</data>
                    </stateField>
                </stateFields>
                <lastModified>2023-12-19</lastModified>
                <contactIds>
                    <contactId linkId="CKTR2023MJ1YJU06AZXP">CTTR2023P5EF3C0002KT</contactId>
                </contactIds>
                <chemicals>
                    <chemical recordid="CVTR2023MJ1YJX06BZXQ">
                        <chemName>METHACROLEIN DIACETATE</chemName>
                        <casNumber>10476-95-6</casNumber>
                        <ehs>true</ehs>
                        <pure>true</pure>
                        <mixture>false</mixture>
                        <solid>false</solid>
                        <liquid>true</liquid>
                        <gas>false</gas>
                        <hazards>
                            <hazard>
                                <category>Explosive</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Flammable (gases, aerosols, liquids, or solids)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Oxidizer (liquid, solid or gas)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Self-reactive</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Pyrophoric (liquid or solid)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Pyrophoric Gas</category>
                                <value>true</value>
                            </hazard>
                            <hazard>
                                <category>Self-heating</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Organic peroxide</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Corrosive to metal</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Gas under pressure (compressed gas)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>In contact with water emits flammable gas</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Combustible Dust</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Acute toxicity (any route of exposure)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Skin corrosion or irritation</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Serious eye damage or eye irritation</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Respiratory or skin sensitization</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Germ cell mutagenicity</category>
                                <value>true</value>
                            </hazard>
                            <hazard>
                                <category>Carcinogenicity</category>
                                <value>true</value>
                            </hazard>
                            <hazard>
                                <category>Reproductive toxicity</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Specific target organ toxicity(single or repeated exposure)</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Aspiration hazard</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Simple Asphyxiant</category>
                                <value>false</value>
                            </hazard>
                            <hazard>
                                <category>Hazard Not Otherwise Classified</category>
                                <value>false</value>
                            </hazard>
                        </hazards>
                        <aveAmount>234</aveAmount>
                        <aveAmountCode>2</aveAmountCode>
                        <maxAmount>234</maxAmount>
                        <maxAmountCode>2</maxAmountCode>
                        <sameAsLastYear>false</sameAsLastYear>
                        <daysOnSite>11</daysOnSite>
                        <maxAmtLargestContainer>234</maxAmtLargestContainer>
                        <belowReportingThresholds>false</belowReportingThresholds>
                        <confidentialStorageLocs>false</confidentialStorageLocs>
                        <tradeSecret>false</tradeSecret>
                        <lastModified>2023-12-19</lastModified>
                        <storageLocations>
                            <storageLocation recordid="CLTR2023MJ1YM106CZXR">
                                <locationDescription>6101 Orr Rd, Charlotte, NC 28213</locationDescription>
                                <storageType>Can</storageType>
                                <pressure>Ambient pressure</pressure>
                                <temperature>Ambient temperature</temperature>
                                <amount unit="pounds">123</amount>
                            </storageLocation>
                        </storageLocations>
                    </chemical>
                </chemicals>
                <facilityIds>
                    <facilityId recordid="FDTR2023MJ1YFW067ZXL" type="D-U-N-S">
                        <id>N/A</id>
                        <description>test description</description>
                    </facilityId>
                    <facilityId recordid="FDTR2023MJ1YFW068ZXM" type="NAICS">
                        <id>111920</id>
                        <description>Cotton Farming</description>
                    </facilityId>
                </facilityIds>
                <phone recordid="PHTR2023QAT88A001U0G">
                    <phoneNumber>123456789</phoneNumber>
                    <phoneType>24-hour</phoneType>
                    				
                </phone>
            </facility>
        </facilities>
        <contacts>
            <contact recordid="CTTR2023P5EF3C0002KT">
                <firstName>Wang</firstName>
                <lastName>Qian</lastName>
                <title>Manager</title>
                <email>Qian.Wang@utdallas.edu</email>
                <mailingAddress>
                    <street>537 Johansen Expy</street>
                    <city>Fairbanks</city>
                    <state>AK</state>
                    <zipcode>99701</zipcode>
                    <country>USA</country>
                </mailingAddress>
                <contactTypes>
                    <contactType>Owner / Operator</contactType>
                    <contactType>Emergency Contact</contactType>
                    <contactType>Tier II Information Contact</contactType>
                </contactTypes>
                <phones>
                    <phone recordid="PHTR2023P5EF3C0007MW">
                        <phoneNumber>907-451-9900</phoneNumber>
                        <phoneType>Mobile - Cell</phoneType>
                    </phone>
                    <phone recordid="PHTR2023P5EF3C0008MW">
                        <phoneNumber>907-451-9901</phoneNumber>
                        <phoneType>24-hour</phoneType>
                    </phone>
                </phones>
                <lastModified>2019-12-19</lastModified>
            </contact>
        </contacts>
    </dataset>
</epcraTier2Dataset>

```
</details>

<details>
  <summary>Tier2 XML data(year-2023)</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Created with Liquid Technologies Online Tools 1.0 (https://www.liquid-technologies.com) -->
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="epcraTier2Dataset">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="dataset">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element name="facilities">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="facility">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="facilityName" type="xs:string" />
                                                    <xs:element name="streetAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedShort" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" />
                                                                <xs:element name="city" />
                                                                <xs:element name="state" />
                                                                <xs:element name="zipcode" />
                                                                <xs:element name="country" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="county" type="xs:string" />
                                                    <xs:element name="fireDistrict" type="xs:string" />
                                                    <xs:element name="latLong">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="latitude" type="xs:decimal" />
                                                                <xs:element name="longitude" type="xs:decimal" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="department" type="xs:string" />
                                                    <xs:element name="notes" type="xs:string" />
                                                    <xs:element name="sitePlanAttached" type="xs:boolean" />
                                                    <xs:element name="siteCoordAbbrevAttached" type="xs:boolean" />
                                                    <xs:element name="dikeDescriptionAttached" type="xs:boolean" />
                                                    <xs:element name="facilityInfoSameAsLastYear" type="xs:boolean" />
                                                    <xs:element name="nameAndTitleOfCertifier" type="xs:string" />
                                                    <xs:element name="dateSigned" type="xs:date" />
                                                    <xs:element name="feesTotal" />
                                                    <xs:element name="phone">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="phoneNumber" type="xs:unsignedInt" />
                                                                <xs:element name="phoneType" type="xs:string" />
                                                            </xs:sequence>
                                                            <xs:attribute name="recordid" type="xs:string" use="required" />
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="manned" type="xs:boolean" />
                                                    <xs:element name="maxNumOccupants" type="xs:unsignedByte" />
                                                    <xs:element name="subjectToChemAccidentPrevention" type="xs:boolean" />
                                                    <xs:element name="subjectToEmergencyPlanning" type="xs:boolean" />
                                                    <xs:element name="stateFields">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="stateField">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="label" type="xs:string" />
                                                                            <xs:element name="t2sFieldname" type="xs:string" />
                                                                            <xs:element name="data" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="required" type="xs:boolean" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                    <xs:element name="contactIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="contactId">
                                                                    <xs:complexType>
                                                                        <xs:simpleContent>
                                                                            <xs:extension base="xs:string">
                                                                                <xs:attribute name="linkId" type="xs:string" use="required" />
                                                                            </xs:extension>
                                                                        </xs:simpleContent>
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="chemicals">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="chemical">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="chemName" type="xs:string" />
                                                                            <xs:element name="casNumber" type="xs:string" />
                                                                            <xs:element name="ehs" type="xs:boolean" />
                                                                            <xs:element name="pure" type="xs:boolean" />
                                                                            <xs:element name="mixture" type="xs:boolean" />
                                                                            <xs:element name="solid" type="xs:boolean" />
                                                                            <xs:element name="liquid" type="xs:boolean" />
                                                                            <xs:element name="gas" type="xs:boolean" />
                                                                            <xs:element name="hazards">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element maxOccurs="unbounded" name="hazard">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="category" type="xs:string" />
                                                                                                    <xs:element name="value" type="xs:boolean" />
                                                                                                </xs:sequence>
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                            <xs:element name="aveAmount" type="xs:unsignedByte" />
                                                                            <xs:element name="aveAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmount" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="sameAsLastYear" type="xs:boolean" />
                                                                            <xs:element name="daysOnSite" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmtLargestContainer" type="xs:unsignedByte" />
                                                                            <xs:element name="belowReportingThresholds" type="xs:boolean" />
                                                                            <xs:element name="confidentialStorageLocs" type="xs:boolean" />
                                                                            <xs:element name="tradeSecret" type="xs:boolean" />
                                                                            <xs:element name="stateFields">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element maxOccurs="unbounded" name="stateField">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="label" type="xs:string" />
                                                                                                    <xs:element name="t2sFieldname" type="xs:string" />
                                                                                                    <xs:element name="data" type="xs:string" />
                                                                                                </xs:sequence>
                                                                                                <xs:attribute name="required" type="xs:boolean" use="required" />
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                            <xs:element name="lastModified" type="xs:date" />
                                                                            <xs:element name="storageLocations">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element name="storageLocation">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="locationDescription" type="xs:string" />
                                                                                                    <xs:element name="storageType" type="xs:string" />
                                                                                                    <xs:element name="pressure" type="xs:string" />
                                                                                                    <xs:element name="temperature" type="xs:string" />
                                                                                                    <xs:element name="amount">
                                                                                                        <xs:complexType>
                                                                                                            <xs:simpleContent>
                                                                                                                <xs:extension base="xs:unsignedByte">
                                                                                                                    <xs:attribute name="unit" type="xs:string" use="required" />
                                                                                                                </xs:extension>
                                                                                                            </xs:simpleContent>
                                                                                                        </xs:complexType>
                                                                                                    </xs:element>
                                                                                                </xs:sequence>
                                                                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="facilityIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="facilityId">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="id" type="xs:string" />
                                                                            <xs:element name="description" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                        <xs:attribute name="type" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                            <xs:element name="contacts">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="contact">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="firstName" type="xs:string" />
                                                    <xs:element name="lastName" type="xs:string" />
                                                    <xs:element name="title" type="xs:string" />
                                                    <xs:element name="email" type="xs:string" />
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedInt" />
                                                                <xs:element name="country" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="contactTypes">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="contactType" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="phones">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="phone">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="phoneNumber" type="xs:string" />
                                                                            <xs:element name="phoneType" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                        </xs:sequence>
                        <xs:attribute name="reportyear" type="xs:unsignedShort" use="required" />
                    </xs:complexType>
                </xs:element>
            </xs:sequence>
            <xs:attribute name="version" type="xs:string" use="required" />
        </xs:complexType>
    </xs:element>
</xs:schema>

```
</details>

<details>
  <summary>Tier2 XML Schema(year-2022)</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- Created with Liquid Technologies Online Tools 1.0 (https://www.liquid-technologies.com) -->
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="https://cameo.noaa.gov/epcra_tier2/data_standard/v1" xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="epcraTier2Dataset">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="dataset">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element name="facilities">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="facility">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="facilityName" type="xs:string" />
                                                    <xs:element name="streetAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedShort" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" />
                                                                <xs:element name="city" />
                                                                <xs:element name="state" />
                                                                <xs:element name="zipcode" />
                                                                <xs:element name="country" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="county" type="xs:string" />
                                                    <xs:element name="fireDistrict" type="xs:string" />
                                                    <xs:element name="latLong">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="latitude" type="xs:decimal" />
                                                                <xs:element name="longitude" type="xs:decimal" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="department" type="xs:string" />
                                                    <xs:element name="notes" type="xs:string" />
                                                    <xs:element name="sitePlanAttached" type="xs:boolean" />
                                                    <xs:element name="siteCoordAbbrevAttached" type="xs:boolean" />
                                                    <xs:element name="dikeDescriptionAttached" type="xs:boolean" />
                                                    <xs:element name="facilityInfoSameAsLastYear" type="xs:boolean" />
                                                    <xs:element name="nameAndTitleOfCertifier" type="xs:string" />
                                                    <xs:element name="dateSigned" type="xs:date" />
                                                    <xs:element name="feesTotal" type="xs:decimal" />
                                                    <xs:element name="manned" type="xs:boolean" />
                                                    <xs:element name="maxNumOccupants" type="xs:unsignedByte" />
                                                    <xs:element name="subjectToChemAccidentPrevention" type="xs:boolean" />
                                                    <xs:element name="subjectToEmergencyPlanning" type="xs:boolean" />
                                                    <xs:element name="stateFields">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="stateField">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="label" type="xs:string" />
                                                                            <xs:element name="t2sFieldname" type="xs:string" />
                                                                            <xs:element name="data" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="required" type="xs:boolean" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                    <xs:element name="contactIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="contactId">
                                                                    <xs:complexType>
                                                                        <xs:simpleContent>
                                                                            <xs:extension base="xs:string">
                                                                                <xs:attribute name="linkId" type="xs:string" use="required" />
                                                                            </xs:extension>
                                                                        </xs:simpleContent>
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="chemicals">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="chemical">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="chemName" type="xs:string" />
                                                                            <xs:element name="casNumber" type="xs:string" />
                                                                            <xs:element name="ehs" type="xs:boolean" />
                                                                            <xs:element name="pure" type="xs:boolean" />
                                                                            <xs:element name="mixture" type="xs:boolean" />
                                                                            <xs:element name="solid" type="xs:boolean" />
                                                                            <xs:element name="liquid" type="xs:boolean" />
                                                                            <xs:element name="gas" type="xs:boolean" />
                                                                            <xs:element name="hazards">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element maxOccurs="unbounded" name="hazard">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="category" type="xs:string" />
                                                                                                    <xs:element name="value" type="xs:boolean" />
                                                                                                </xs:sequence>
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                            <xs:element name="aveAmount" type="xs:unsignedByte" />
                                                                            <xs:element name="aveAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmount" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmountCode" type="xs:unsignedByte" />
                                                                            <xs:element name="sameAsLastYear" type="xs:boolean" />
                                                                            <xs:element name="daysOnSite" type="xs:unsignedByte" />
                                                                            <xs:element name="maxAmtLargestContainer" type="xs:unsignedByte" />
                                                                            <xs:element name="belowReportingThresholds" type="xs:boolean" />
                                                                            <xs:element name="confidentialStorageLocs" type="xs:boolean" />
                                                                            <xs:element name="tradeSecret" type="xs:boolean" />
                                                                            <xs:element name="lastModified" type="xs:date" />
                                                                            <xs:element name="storageLocations">
                                                                                <xs:complexType>
                                                                                    <xs:sequence>
                                                                                        <xs:element name="storageLocation">
                                                                                            <xs:complexType>
                                                                                                <xs:sequence>
                                                                                                    <xs:element name="locationDescription" type="xs:string" />
                                                                                                    <xs:element name="storageType" type="xs:string" />
                                                                                                    <xs:element name="pressure" type="xs:string" />
                                                                                                    <xs:element name="temperature" type="xs:string" />
                                                                                                    <xs:element name="amount">
                                                                                                        <xs:complexType>
                                                                                                            <xs:simpleContent>
                                                                                                                <xs:extension base="xs:unsignedByte">
                                                                                                                    <xs:attribute name="unit" type="xs:string" use="required" />
                                                                                                                </xs:extension>
                                                                                                            </xs:simpleContent>
                                                                                                        </xs:complexType>
                                                                                                    </xs:element>
                                                                                                </xs:sequence>
                                                                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                                            </xs:complexType>
                                                                                        </xs:element>
                                                                                    </xs:sequence>
                                                                                </xs:complexType>
                                                                            </xs:element>
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="facilityIds">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="facilityId">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="id" type="xs:string" />
                                                                            <xs:element name="description" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                        <xs:attribute name="type" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="phone">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="phoneNumber" type="xs:unsignedInt" />
                                                                <xs:element name="phoneType" type="xs:string" />
                                                            </xs:sequence>
                                                            <xs:attribute name="recordid" type="xs:string" use="required" />
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                            <xs:element name="contacts">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="contact">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="firstName" type="xs:string" />
                                                    <xs:element name="lastName" type="xs:string" />
                                                    <xs:element name="title" type="xs:string" />
                                                    <xs:element name="email" type="xs:string" />
                                                    <xs:element name="mailingAddress">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element name="street" type="xs:string" />
                                                                <xs:element name="city" type="xs:string" />
                                                                <xs:element name="state" type="xs:string" />
                                                                <xs:element name="zipcode" type="xs:unsignedInt" />
                                                                <xs:element name="country" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="contactTypes">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="contactType" type="xs:string" />
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="phones">
                                                        <xs:complexType>
                                                            <xs:sequence>
                                                                <xs:element maxOccurs="unbounded" name="phone">
                                                                    <xs:complexType>
                                                                        <xs:sequence>
                                                                            <xs:element name="phoneNumber" type="xs:string" />
                                                                            <xs:element name="phoneType" type="xs:string" />
                                                                        </xs:sequence>
                                                                        <xs:attribute name="recordid" type="xs:string" use="required" />
                                                                    </xs:complexType>
                                                                </xs:element>
                                                            </xs:sequence>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="lastModified" type="xs:date" />
                                                </xs:sequence>
                                                <xs:attribute name="recordid" type="xs:string" use="required" />
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                        </xs:sequence>
                        <xs:attribute name="reportyear" type="xs:unsignedShort" use="required" />
                    </xs:complexType>
                </xs:element>
            </xs:sequence>
            <xs:attribute name="version" type="xs:string" use="required" />
        </xs:complexType>
    </xs:element>
</xs:schema>

```
</details>

<details>
  <summary>Schema comparision output</summary>

```xml
<Element> complexType of tier2 is different from eplan for <Element name= epcraTier2Dataset>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =epcraTier2Dataset>
<Element> complexType of tier2 is different from eplan for <Element name= dataset>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =dataset>
<Element> complexType of tier2 is different from eplan for <Element name= facilities>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =facilities>
<Element> complexType of tier2 is different from eplan for <Element name= facility>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =facility>
<Element> complexType of tier2 is different from eplan for <Element name= chemicals>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =chemicals>
<Element> complexType of tier2 is different from eplan for <Element name= chemical>
<ComplexType> tier2 <sequence> schema differs from eplan for <Element name =chemical>
<ComplexType> Tier2 have an additional elements in <Sequence> :stateFields
<Sequence> Tier2 has an Element type as null but eplan has an Element type as xs:decimal for <Element name =feesTotal>


```
</details>


<details>
  <summary>Tier2 XML data difference</summary>

```xml
<Dataset>: Reportyear for tier2 is 2023 but for eplan is 2022

```
</details>

# Ignore Properties Feature

<details>
  <summary>Tier2 XML data</summary>

```xml
<epcraTier2Dataset version="1.0.0" xmlns="https://cameo.noaa.gov/epcra_tier2/data_standard/v1">
    <dataset reportyear="2022">
        <facilities>
            <facility recordid="FATR2022S354HF0001YU">
                <facilityName>Comcast Cable Communications Management, LLC (FEIN:23-2837543-TS)-50 Marco Lake Drive</facilityName>
                <dateSigned>2023-01-18</dateSigned>
                ...................................
                ...................................
            </facility>
        </facilities>
        .........................
        .........................
    </dataset>
</epcraTier2Dataset>

```
</details>

<details>
  <summary>Eplan XML data</summary>

```xml
<epcraTier2Dataset version="1.0.0" xmlns="https://cameo.noaa.gov/epcra_tier2/data_standard/v1">
    <dataset reportyear="2022">
        <facilities>
            <facility recordid="FATR2022S354HF0001YU">
                <facilityName>Comcast Cable Communications Management, LLC (FEIN:23-2837543-TS)-50 Marco Lake Drive</facilityName>
                <dateSigned>2023-01-17</dateSigned>
                ...................................
                ...................................
            </facility>
        </facilities>
        .........................
        .........................
    </dataset>
</epcraTier2Dataset>

```
</details>

<details>
  <summary>Compare Data Output</summary>

```xml
<Facility>: DateSigned for tier2 is Wed Jan 18 00:00:00 CST 2023 but for eplan is Tue Jan 17 00:00:00 CST 2023

```
</details>

We can ignore Attributes by setting in IgnoreAttributes Enum class -  **Facility(new HashSet<>(Set.of("DateSigned","lastModified","FacilityIds","recordid","ContactIds")))**