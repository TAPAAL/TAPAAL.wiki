### Version 3.0 Format (Draft)
Designed to solve some of the legacy problem wrt. the current file format. There is currently no easy way for detect the format and features used, and
it mixes with the PNML format although we are to following it.

### Version 2.0 Format
With the release of TAPAAL version 2.0 and introduction of templates the XML format also changed.
  * TapnXmlLoader: The current 2.0 format
  * TapnLagacyXmlLoader: Parses the old 1.0 format (tested back to version 1.1)

When loading a net TAPAAL will first try to load it using the current format, if that fails it fallbacks to TapnLagacyXmlLoader.

In version 3.5.0 the XML files was renamed from XML to tapn, it however still uses the 2.0 file format.

In the current trunk (expected version 4.0) the feature tag was added
```
<pnml>
  [...]
  <feature isGame="false" isTimed="true"/>
</pnml>
```
The tag defines a projection from the general (Color Timed Arc Petrinet Game) to a subset. The gui uses this to restrict the features that can be used.
The feature tag does not change how the net is saved or parsed, its only used for an visual projecton. 

``` XML

<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<pnml xmlns="http://www.informatik.hu-berlin.de/top/pnml/ptNetb">
  <net active="true" id="TAPN1" type="P/T net">
    <labels border="false" height="40" positionX="639" positionY="86" width="109">Annotation No boarder</labels>
    <labels border="true" height="40" positionX="630" positionY="143" width="109">Annotation Transparent</labels>
    <labels border="true" height="24" positionX="636" positionY="47" width="109">Test Annotation</labels>
    <place displayName="true" id="P0" initialMarking="0" invariant="&lt; inf" name="P0" nameOffsetX="-5" nameOffsetY="35" positionX="45" positionY="15"/>
    <place displayName="true" id="P1" initialMarking="0" invariant="&lt; inf" name="P1" nameOffsetX="-5" nameOffsetY="35" positionX="240" positionY="30"/>
    <place displayName="true" id="P2" initialMarking="0" invariant="&lt; inf" name="P2" nameOffsetX="-5" nameOffsetY="35" positionX="465" positionY="30"/>
    <place displayName="true" id="P3" initialMarking="0" invariant="&lt; inf" name="P3" nameOffsetX="-5" nameOffsetY="35" positionX="45" positionY="240"/>
    <place displayName="true" id="P4" initialMarking="0" invariant="&lt; inf" name="P4" nameOffsetX="-5" nameOffsetY="35" positionX="240" positionY="240"/>
    <place displayName="true" id="P5" initialMarking="5" invariant="&lt; inf" name="P5" nameOffsetX="-5" nameOffsetY="35" positionX="105" positionY="330"/>
    <place displayName="false" id="P6" initialMarking="0" invariant="&lt; inf" name="P6" nameOffsetX="-5" nameOffsetY="35" positionX="105" positionY="390"/>
    <place displayName="true" id="P7" initialMarking="0" invariant="&lt; 6" name="P7" nameOffsetX="-5" nameOffsetY="35" positionX="105" positionY="450"/>
    <transition angle="0" displayName="true" id="T0" infiniteServer="false" name="T0" nameOffsetX="-5" nameOffsetY="35" positionX="45" positionY="120" priority="0" urgent="false"/>
    <transition angle="0" displayName="true" id="T1" infiniteServer="false" name="T1" nameOffsetX="-5" nameOffsetY="35" positionX="240" positionY="120" priority="0" urgent="false"/>
    <transition angle="0" displayName="true" id="T2" infiniteServer="false" name="T2" nameOffsetX="-5" nameOffsetY="35" positionX="465" positionY="240" priority="0" urgent="false"/>
    <transition angle="45" displayName="true" id="T3" infiniteServer="false" name="T3" nameOffsetX="-5" nameOffsetY="35" positionX="300" positionY="330" priority="0" urgent="false"/>
    <arc id="P0 to T0" inscription="[0,inf)" nameOffsetX="0" nameOffsetY="0" source="P0" target="T0" type="timed" weight="1">
      <arcpath arcPointType="false" id="0" xCoord="60" yCoord="45"/>
      <arcpath arcPointType="false" id="1" xCoord="60" yCoord="120"/>
    </arc>
    <arc id="P2 to T2" inscription="[0,inf)" nameOffsetX="0" nameOffsetY="0" source="P2" target="T2" type="timed" weight="1">
      <arcpath arcPointType="false" id="0" xCoord="469" yCoord="56"/>
      <arcpath arcPointType="false" id="1" xCoord="409" yCoord="124"/>
      <arcpath arcPointType="false" id="2" xCoord="559" yCoord="139"/>
      <arcpath arcPointType="false" id="3" xCoord="409" yCoord="199"/>
      <arcpath arcPointType="false" id="4" xCoord="474" yCoord="255"/>
    </arc>
    <arc id="T0 to P3" inscription="1" nameOffsetX="0" nameOffsetY="0" source="T0" target="P3" type="normal" weight="1">
      <arcpath arcPointType="false" id="0" xCoord="60" yCoord="150"/>
      <arcpath arcPointType="false" id="1" xCoord="60" yCoord="240"/>
    </arc>
    <arc id="P1 to T1" inscription="[0,inf):1" nameOffsetX="0" nameOffsetY="0" source="P1" target="T1" type="transport" weight="1">
      <arcpath arcPointType="false" id="0" xCoord="255" yCoord="60"/>
      <arcpath arcPointType="false" id="1" xCoord="255" yCoord="120"/>
    </arc>
    <arc id="T1 to P4" inscription="[0,inf):1" nameOffsetX="0" nameOffsetY="0" source="T1" target="P4" type="transport" weight="1">
      <arcpath arcPointType="false" id="0" xCoord="255" yCoord="150"/>
      <arcpath arcPointType="false" id="1" xCoord="255" yCoord="240"/>
    </arc>
  </net>
  <query active="true" approximationDenominator="0" capacity="3" discreteInclusion="false" enableOverApproximation="false" enableUnderApproximation="false" extrapolationOption="AUTOMATIC" gcd="true" hashTableSize="MB_16" inclusionPlaces="*NONE*" name="Query Comment/Name Here" overApproximation="false" pTrie="true" query="EF (TAPN1.P3 == 1 and TAPN1.P2 == 1)" reduction="false" reductionOption="STANDARD" searchOption="BFS" symmetry="false" timeDarts="true" traceOption="FASTEST" useStubbornReduction="true"/>
  <k-bound bound="3"/>
</pnml>
```


### Version 1 Format

The version 1 format was a naive extension of the original PIPE xml/PNML format. Used from version 0 to version 2 of TAPAAL.

XML Output from version 1.1
``` xml
<?xml version="1.0" encoding="ISO-8859-1"?><pnml>
    <net id="Net-One" type="P/T net">
        <labels x="636" y="83" width="106" height="37" border="false">
            <text>Annotation No boarder</text>
        </labels>
        <labels x="627" y="140" width="106" height="37" border="true">
            <text>Annotation Transparent</text>
        </labels>
        <labels x="633" y="44" width="106" height="21" border="true">
            <text>Test Annotation</text>
        </labels>
        <place id="P0">
            <graphics>
                <position x="45.0" y="15.0"/>
            </graphics>
            <name>
                <value>P0</value>
                <graphics>
                    <offset x="-5.0" y="35.0"/>
                </graphics>
            </name>
            <initialMarking>
                <value>0</value>
                <graphics>
                    <offset x="0.0" y="0.0"/>
                </graphics>
            </initialMarking>
            <capacity>
                <value>0</value>
            </capacity>
            <invariant>
                <value>&lt;inf</value>
            </invariant>
        </place>
        <place id="P1">
            <graphics>
                <position x="240.0" y="30.0"/>
            </graphics>
            <name>
                <value>P1</value>
                <graphics>
                    <offset x="-5.0" y="35.0"/>
                </graphics>
            </name>
            <initialMarking>
                <value>0</value>
                <graphics>
                    <offset x="0.0" y="0.0"/>
                </graphics>
            </initialMarking>
            <capacity>
                <value>0</value>
            </capacity>
            <invariant>
                <value>&lt;inf</value>
            </invariant>
        </place>
        <place id="P2">
            <graphics>
                <position x="465.0" y="30.0"/>
            </graphics>
            <name>
                <value>P2</value>
                <graphics>
                    <offset x="-5.0" y="35.0"/>
                </graphics>
            </name>
            <initialMarking>
                <value>0</value>
                <graphics>
                    <offset x="0.0" y="0.0"/>
                </graphics>
            </initialMarking>
            <capacity>
                <value>0</value>
            </capacity>
            <invariant>
                <value>&lt;inf</value>
            </invariant>
        </place>
        <place id="P3">
            <graphics>
                <position x="45.0" y="240.0"/>
            </graphics>
            <name>
                <value>P3</value>
                <graphics>
                    <offset x="-5.0" y="35.0"/>
                </graphics>
            </name>
            <initialMarking>
                <value>0</value>
                <graphics>
                    <offset x="0.0" y="0.0"/>
                </graphics>
            </initialMarking>
            <capacity>
                <value>0</value>
            </capacity>
            <invariant>
                <value>&lt;inf</value>
            </invariant>
        </place>
        <place id="P4">
            <graphics>
                <position x="240.0" y="240.0"/>
            </graphics>
            <name>
                <value>P4</value>
                <graphics>
                    <offset x="-5.0" y="35.0"/>
                </graphics>
            </name>
            <initialMarking>
                <value>0</value>
                <graphics>
                    <offset x="0.0" y="0.0"/>
                </graphics>
            </initialMarking>
            <capacity>
                <value>0</value>
            </capacity>
            <invariant>
                <value>&lt;inf</value>
            </invariant>
        </place>
        <place id="P5">
            <graphics>
                <position x="105.0" y="330.0"/>
            </graphics>
            <name>
                <value>P5</value>
                <graphics>
                    <offset x="-5.0" y="35.0"/>
                </graphics>
            </name>
            <initialMarking>
                <value>5</value>
                <graphics>
                    <offset x="0.0" y="0.0"/>
                </graphics>
            </initialMarking>
            <capacity>
                <value>0</value>
            </capacity>
            <invariant>
                <value>&lt;inf</value>
            </invariant>
        </place>
        <place id="P6">
            <graphics>
                <position x="105.0" y="390.0"/>
            </graphics>
            <name>
                <value>P6</value>
                <graphics>
                    <offset x="-5.0" y="35.0"/>
                </graphics>
            </name>
            <initialMarking>
                <value>0</value>
                <graphics>
                    <offset x="0.0" y="0.0"/>
                </graphics>
            </initialMarking>
            <capacity>
                <value>0</value>
            </capacity>
            <invariant>
                <value>&lt;inf</value>
            </invariant>
        </place>
        <place id="P7">
            <graphics>
                <position x="105.0" y="450.0"/>
            </graphics>
            <name>
                <value>P7</value>
                <graphics>
                    <offset x="-5.0" y="35.0"/>
                </graphics>
            </name>
            <initialMarking>
                <value>0</value>
                <graphics>
                    <offset x="0.0" y="0.0"/>
                </graphics>
            </initialMarking>
            <capacity>
                <value>0</value>
            </capacity>
            <invariant>
                <value>&lt;6</value>
            </invariant>
        </place>
        <transition id="T0">
            <graphics>
                <position x="45.0" y="120.0"/>
            </graphics>
            <name>
                <value>T0</value>
                <graphics>
                    <offset x="-5.0" y="35.0"/>
                </graphics>
            </name>
            <orientation>
                <value>0</value>
            </orientation>
            <rate>
                <value>1.0</value>
            </rate>
            <timed>
                <value>false</value>
            </timed>
            <infiniteServer>
                <value>false</value>
            </infiniteServer>
            <priority>
                <value>1</value>
            </priority>
        </transition>
        <transition id="T1">
            <graphics>
                <position x="240.0" y="120.0"/>
            </graphics>
            <name>
                <value>T1</value>
                <graphics>
                    <offset x="-5.0" y="35.0"/>
                </graphics>
            </name>
            <orientation>
                <value>0</value>
            </orientation>
            <rate>
                <value>1.0</value>
            </rate>
            <timed>
                <value>false</value>
            </timed>
            <infiniteServer>
                <value>false</value>
            </infiniteServer>
            <priority>
                <value>1</value>
            </priority>
        </transition>
        <transition id="T2">
            <graphics>
                <position x="465.0" y="240.0"/>
            </graphics>
            <name>
                <value>T2</value>
                <graphics>
                    <offset x="-5.0" y="35.0"/>
                </graphics>
            </name>
            <orientation>
                <value>0</value>
            </orientation>
            <rate>
                <value>1.0</value>
            </rate>
            <timed>
                <value>false</value>
            </timed>
            <infiniteServer>
                <value>false</value>
            </infiniteServer>
            <priority>
                <value>1</value>
            </priority>
        </transition>
        <transition id="T3">
            <graphics>
                <position x="300.0" y="330.0"/>
            </graphics>
            <name>
                <value>T3</value>
                <graphics>
                    <offset x="-5.0" y="35.0"/>
                </graphics>
            </name>
            <orientation>
                <value>45</value>
            </orientation>
            <rate>
                <value>1.0</value>
            </rate>
            <timed>
                <value>false</value>
            </timed>
            <infiniteServer>
                <value>false</value>
            </infiniteServer>
            <priority>
                <value>1</value>
            </priority>
        </transition>
        <arc id="P0 to T0" source="P0" target="T0">
            <graphics/>
            <inscription>
                <value>[0,inf)</value>
                <graphics/>
            </inscription>
            <tagged>
                <value>false</value>
            </tagged>
            <arcpath id="000" x="57" y="41" curvePoint="false"/>
            <arcpath id="001" x="57" y="117" curvePoint="false"/>
            <type value="timed"/>
        </arc>
        <arc id="P1 to T1" source="P1" target="T1">
            <graphics/>
            <inscription>
                <value>[0,inf):1</value>
                <graphics/>
            </inscription>
            <tagged>
                <value>false</value>
            </tagged>
            <arcpath id="000" x="252" y="56" curvePoint="false"/>
            <arcpath id="001" x="252" y="117" curvePoint="false"/>
            <type value="transport"/>
        </arc>
        <arc id="P2 to T2" source="P2" target="T2">
            <graphics/>
            <inscription>
                <value>[0,inf)</value>
                <graphics/>
            </inscription>
            <tagged>
                <value>false</value>
            </tagged>
            <arcpath id="000" x="466" y="52" curvePoint="false"/>
            <arcpath id="001" x="403" y="118" curvePoint="false"/>
            <arcpath id="002" x="553" y="133" curvePoint="false"/>
            <arcpath id="003" x="403" y="193" curvePoint="false"/>
            <arcpath id="004" x="471" y="252" curvePoint="false"/>
            <type value="timed"/>
        </arc>
        <arc id="T0 to P3" source="T0" target="P3">
            <graphics/>
            <inscription>
                <value>1</value>
                <graphics/>
            </inscription>
            <tagged>
                <value>false</value>
            </tagged>
            <arcpath id="000" x="57" y="147" curvePoint="false"/>
            <arcpath id="001" x="57" y="237" curvePoint="false"/>
            <type value="normal"/>
        </arc>
        <arc id="T1 to P4" source="T1" target="P4">
            <graphics/>
            <inscription>
                <value>[0,inf):1</value>
                <graphics/>
            </inscription>
            <tagged>
                <value>false</value>
            </tagged>
            <arcpath id="000" x="252" y="147" curvePoint="false"/>
            <arcpath id="001" x="253" y="148" curvePoint="false"/>
            <arcpath id="002" x="252" y="237" curvePoint="false"/>
            <type value="transport"/>
        </arc>
        <queries name="Query Comment/Name Here" traceOption="FASTEST" searchOption="BFS" hashTableSize="null" extrapolationOption="null" reductionOption="ADV_NOSYM">
            <capacity>
                <value>3</value>
            </capacity>
            <query>
                <value>E&lt;&gt;(( P3 == 1 ) &amp;&amp; ( P2 == 1 ))</value>
            </query>
        </queries>
    </net>
</pnml>
```
NB
  *  It seems that transparent annotations property transparent is not saved

![](https://raw.githubusercontent.com/wiki/TAPAAL/TAPAAL/images/tapaal-feature-test-net-image.png)