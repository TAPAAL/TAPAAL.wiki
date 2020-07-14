### Version 3.0 Format (Draft)
Designed to solve some of the legacy problem wrt. the current file format. There is currently no easy way for detect the format and features used, and
it mixes with the PNML format although we are to following it.

### Version 2.0 Format
With the release of TAPAAL version 2.0 and introduction of templates the XML format also changed.
  * TapnXmlLoader: The current 2.0 format
  * TapnLagacyXmlLoader: Parses the old 1.0 format (tested back to version 1.1)

When loading a net TAPAAL will first try to load it using the current format, if that fails it fallbacks to TapnLagacyXmlLoader.

In version 3.5.0 the XML files was renamed from XML to tapn, it however still uses the 2.0 file format.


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