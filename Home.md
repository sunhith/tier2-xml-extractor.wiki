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
        <streetAddress>
            <street>43300 AL-225</street>
            <city>Bay Minette</city>
            <state>AL</state>
            <zipcode>36507</zipcode>
        </streetAddress>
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
        <streetAddress>
            <street>43300 AL-225</street>
            <city>Bay Minette</city>
            <state>AL</state>
            <zipcode>36507</zipcode>
        </streetAddress>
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
