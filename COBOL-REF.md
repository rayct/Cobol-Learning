# COBOL Cheat Sheet
## Hierarchical Language Reference

**Compiler target:** GnuCOBOL 3.x  
**Secondary target:** IBM Enterprise COBOL / z/OS

---

# LEVEL 1 — PROGRAM STRUCTURE

| Keyword | Meaning |
|---|---|
| IDENTIFICATION | Identifies the program |
| ID | Abbreviation for IDENTIFICATION |
| PROGRAM-ID | Names the program |
| ENVIRONMENT | Defines the environment |
| DATA | Defines program data |
| PROCEDURE | Contains executable instructions |
| DIVISION | Major program subdivision |
| SECTION | Subdivision within a division |
| PARAGRAPH | Named block of instructions |
| END | Terminates certain language constructs |
| STOP RUN | Terminates the run unit |
| GOBACK | Returns from a program |
| EXIT | Exits certain program structures |

Example:

```cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. HELLO-WORLD.

DATA DIVISION.
WORKING-STORAGE SECTION.

01 WS-NAME PIC X(20).

PROCEDURE DIVISION.
    DISPLAY "HELLO WORLD".
    STOP RUN.
```

# LEVEL 2 — DATA DEFINITION

## 2.1 Data hierarchy

| Keyword | Meaning |
|---|---|
| DATA | Data division |
| WORKING-STORAGE | Persistent program working data |
| LOCAL-STORAGE | Local data |
| LINKAGE | Parameters and externally supplied data |
| FILE SECTION | File record definitions |
| FD | File description |
| SD | Sort description |
| 01 | Top-level record |
| 02–49 | Nested data levels |
| 66 | RENAMES |
| 77 | Independent data item |
| 78 | Constant |
| 88 | Condition name |

## 2.2 Data formats

| Keyword | Meaning |
|---|---|
| PIC | Picture clause |
| PICTURE | Full form of PIC |
| X | Alphanumeric character |
| A | Alphabetic character |
| 9 | Numeric digit |
| V | Implied decimal point |
| S | Signed numeric |
| P | Assumed scaling position |
| VALUE | Initial value |
| USAGE | Storage representation |
| DISPLAY | Display-format storage |
| COMP | Binary computational storage |
| COMP-1 | Single-precision floating point |
| COMP-2 | Double-precision floating point |
| COMP-3 | Packed decimal |
| COMP-5 | Native binary representation |
| COMPUTATIONAL | Alternative COMP terminology |
| COMPUTATIONAL-3 | Alternative COMP-3 terminology |
| SIGN | Sign representation |
| JUSTIFIED | Data alignment |
| OCCURS | Repeated data structures |
| REDEFINES | Alternative data interpretation |
| RENAMES | Alternative grouping |
| DEPENDING | Variable occurrence count |
| INDEXED | Indexed table |
| SYNCHRONIZED | Alignment |
| BLANK | Blank handling |
| EXTERNAL | External data |
| GLOBAL | Globally accessible data |

Example:

```cobol
01 WS-CUSTOMER.
   05 WS-CUSTOMER-ID PIC 9(8).
   05 WS-CUSTOMER-NAME PIC X(30).
   05 WS-BALANCE PIC S9(9)V99 COMP-3.
```

# LEVEL 3 — DATA MOVEMENT

| Keyword | Meaning |
|---|---|
| MOVE | Transfer data |
| INITIALIZE | Initialise data |
| SET | Set a value or condition |
| TO | Destination |
| FROM | Source |
| GIVING | Arithmetic result destination |
| INTO | Destination |
| CORRESPONDING | Match corresponding fields |
| CORR | Abbreviation for CORRESPONDING |
| VALUE | Assign initial value |
| VALUES | Multiple values |

Example:

```cobol
MOVE 100 TO WS-AMOUNT.
INITIALIZE WS-CUSTOMER.
```

# LEVEL 4 — ARITHMETIC

| Keyword | Meaning |
|---|---|
| ADD | Addition |
| SUBTRACT | Subtraction |
| MULTIPLY | Multiplication |
| DIVIDE | Division |
| COMPUTE | General arithmetic expression |
| ROUNDED | Apply rounding |
| REMAINDER | Division remainder |
| ON SIZE ERROR | Arithmetic overflow handling |
| NOT ON SIZE ERROR | No arithmetic overflow |
| CORRESPONDING | Operate on matching fields |
| GIVING | Store calculated result |

Example:

```cobol
COMPUTE WS-TOTAL = WS-PRICE * WS-QUANTITY.
```

# LEVEL 5 — CONDITIONAL LOGIC

| Keyword | Meaning |
|---|---|
| IF | Conditional execution |
| ELSE | Alternative branch |
| ELSE IF | Additional conditional branch |
| END-IF | End conditional |
| EVALUATE | Multi-branch selection |
| WHEN | Matching condition |
| WHEN OTHER | Default branch |
| AND | Logical AND |
| OR | Logical OR |
| NOT | Logical negation |
| TRUE | True condition |
| FALSE | False condition |
| IS | Condition connector |
| ARE | Condition connector |
| ALSO | Multiple selection conditions |

Example:

```cobol
IF WS-BALANCE > 1000
    DISPLAY "HIGH BALANCE"
ELSE
    DISPLAY "NORMAL BALANCE"
END-IF.
```

# LEVEL 6 — ITERATION AND CONTROL FLOW

| Keyword | Meaning |
|---|---|
| PERFORM | Execute paragraph or procedure |
| UNTIL | Repeat until condition |
| VARYING | Incrementing loop |
| TIMES | Repeat specified number of times |
| WITH | Loop control |
| TEST | Loop test positioning |
| AFTER | Additional loop control |
| GO TO | Transfer control |
| GOBACK | Return from program |
| EXIT | Exit construct |
| CONTINUE | No-operation statement |
| STOP RUN | Terminate execution |
| THRU | Execute through a paragraph |
| THROUGH | Full form of THRU |

Example:

```cobol
PERFORM VARYING WS-COUNT FROM 1 BY 1
    UNTIL WS-COUNT > 10
    DISPLAY WS-COUNT
END-PERFORM.
```

# LEVEL 7 — FILE OPERATIONS

| Keyword | Meaning |
|---|---|
| SELECT | Declare file assignment |
| ASSIGN | Assign external file |
| FD | File description |
| SD | Sort file description |
| ORGANIZATION | File organisation |
| ACCESS | Access mode |
| MODE | File mode |
| OPEN | Open file |
| INPUT | Input mode |
| OUTPUT | Output mode |
| EXTEND | Append mode |
| I-O | Input/output mode |
| READ | Read record |
| WRITE | Write record |
| REWRITE | Update existing record |
| DELETE | Delete record |
| CLOSE | Close file |
| RECORD | Record definition |
| FILE STATUS | File status information |
| AT END | End-of-file condition |
| NOT AT END | Record available |
| INVALID KEY | Invalid key condition |
| NOT INVALID KEY | Valid key condition |

Example:

```cobol
OPEN INPUT CUSTOMER-FILE

READ CUSTOMER-FILE
    AT END
        DISPLAY "END OF FILE"
END-READ

CLOSE CUSTOMER-FILE.
```

# LEVEL 8 — STRING OPERATIONS

| Keyword | Meaning |
|---|---|
| STRING | Combine strings |
| UNSTRING | Split strings |
| INSPECT | Examine or replace characters |
| DELIMITED | Define string boundaries |
| BY | Delimiter |
| INTO | Destination |
| WITH POINTER | String position |
| TALLYING | Count occurrences |
| REPLACING | Replace characters |
| CONVERTING | Convert characters |
| LEADING | Beginning of string |
| TRAILING | End of string |
| ALL | All occurrences |

# LEVEL 9 — TABLES AND SORTING

| Keyword | Meaning |
|---|---|
| OCCURS | Repeated entries |
| INDEX | Table index |
| INDEXED | Indexed table |
| SEARCH | Search table |
| SEARCH ALL | Binary table search |
| SORT | Sort records |
| ASCENDING | Ascending order |
| DESCENDING | Descending order |
| KEY | Key field |
| DUPLICATES | Duplicate values |
| COLLATING | Collating sequence |
| SEQUENCE | Sequence |
| RELEASE | Release sort record |
| RETURN | Retrieve sorted record |

# LEVEL 10 — PROGRAM COMMUNICATION

| Keyword | Meaning |
|---|---|
| CALL | Call another program |
| USING | Pass parameters |
| BY REFERENCE | Pass reference |
| BY CONTENT | Pass value |
| BY VALUE | Pass value |
| RETURNING | Return result |
| CANCEL | Cancel program |
| ENTRY | Alternative entry point |
| PROGRAM-ID | Program identifier |
| COMMON | Shared program |
| INITIAL | Initial program state |
| EXTERNAL | External data |

# LEVEL 11 — INPUT AND OUTPUT

| Keyword | Meaning |
|---|---|
| ACCEPT | Obtain input |
| DISPLAY | Display output |
| UPON | Output destination |
| FROM | Input source |
| ADVANCING | Line advancement |
| BEFORE | Before operation |
| AFTER | After operation |
| LINE | Screen line |
| COLUMN | Screen column |
| SCREEN | Screen handling |
| ERASE | Clear screen area |
| BLANK | Blank screen area |

# LEVEL 12 — ERROR HANDLING

| Keyword | Meaning |
|---|---|
| INVALID | Invalid condition |
| AT END | End-of-file condition |
| NOT AT END | Not end-of-file |
| ON SIZE ERROR | Arithmetic error |
| NOT ON SIZE ERROR | No arithmetic error |
| FILE STATUS | File operation status |
| EXCEPTION | Exception condition |
| NOT EXCEPTION | No exception |
| ON OVERFLOW | Overflow handling |
| NOT ON OVERFLOW | No overflow |
| END-READ | End of READ |
| END-WRITE | End of WRITE |
| END-CALL | End of CALL |
| END-IF | End of IF |
| END-EVALUATE | End of EVALUATE |

# LEVEL 13 — CONDITIONS AND OPERATORS

| Keyword | Meaning |
|---|---|
| AND | Logical conjunction |
| OR | Logical disjunction |
| NOT | Logical negation |
| EQUAL | Equality |
| GREATER | Greater-than comparison |
| LESS | Less-than comparison |
| THAN | Comparison connector |
| IS | Condition connector |
| POSITIVE | Positive value |
| NEGATIVE | Negative value |
| ZERO | Zero value |
| ZEROES | Alternative spelling |
| ZEROS | Alternative spelling |
| NUMERIC | Numeric class |
| ALPHABETIC | Alphabetic class |
| ALPHANUMERIC | Alphanumeric class |
| HIGH-VALUE | Highest collating value |
| LOW-VALUE | Lowest collating value |
| SPACE | Space character |
| SPACES | Space characters |

# LEVEL 14 — INTRINSIC FUNCTIONS

Common examples:

| Function | Purpose |
|---|---|
| ABS | Absolute value |
| ACOS | Arccosine |
| ASIN | Arcsine |
| ATAN | Arctangent |
| COS | Cosine |
| SIN | Sine |
| TAN | Tangent |
| SQRT | Square root |
| EXP | Exponential |
| LOG | Natural logarithm |
| LOG10 | Base-10 logarithm |
| MOD | Modulus |
| REM
