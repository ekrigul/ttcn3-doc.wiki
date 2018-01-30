# Reference (simplified)
    
For detailed TTCN3 language reference, please refer to:
* <a href="http://www.ttcn-3.org/files/TTCN3_P.pdf" target="new">TTCN-3 Course presentation material</a>, or
* <a href="https://www.eclipse.org/downloads/download.php?file=/titan/TitanDocuments_6_2_0.zip" target="new">TITAN documentation package</a> - TITAN reference documentation

# TTCN3 Types

## Basic types (as usual)

### Boolean 
```ttcn
var boolean is_allowed := true;         // can be [true/false]
```
### Enumerated

```ttcm
type enumerated Colors
{
    RED     (0),
    YELLOW  (1),
    GREEN   (10)
}
    
var Colors color := RED;    
```
### Integer
```ttcn
var integer a := 120;
```
### Float
```ttcn
var float b := 1.34;
```
### Strings
```ttcn
var charstring              ch = "qwerty";      // normal character string
var universal charstring    chu = "áéeqü";      // UTF string
var bitstring               b = '0100010101'B;  // bit string, elements can be: [0/1]
var octetstring             o = '12f40034'O;    // octet string, octets can be: [00-ff]
var hexstring               h = '00ff'H;        // hextring
```

#### operations
```ttcn
var charstring a := "AAA" & "BBB";      // concatenation: "AAABBB"
var charstring b := substr(a, 0, 4);    // substring (string, start_index, length): "AAAB"
var integer l := lengthof(a);           // length of string: 6
```

## Special Types

### Verdict
```ttcn
var verdicttype v := fail;              // valid values are: [none/pass/fail/inconc/error]
```
    
### Port, Component
```ttcn
type component testComponent            // component type: testComponent
{
    port STDINOUTmsg_PT testPort;       // with STDINOUTmsg_PT port type
}
```

## Structured Types

### Record
```ttcn
type record MsgHeader
{
    integer     messageLength,
    boolean     valid optional;         // this field is optional
}
```

#### operations
```ttcn
var MsgHeader header := {               // set record fields
    messageLength :=    12,
    valid :=            omit            // optional field must be set to omit if not present
}
var integer l = header.messageLength;   // reference a record field
```

