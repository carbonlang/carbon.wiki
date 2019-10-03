# CARBON PROGRAMMING LANGUAGE

SourceFile = { ImportDecl } { ModuleDecl | Declaration | FunctionDecl } .

# Digits

DecimalDigit = "0" ... "9" .
BinaryDigit  = "0" | "1" .
OctalDigit   = "0" ... "7" .
HexDigit     = "0" ... "9" | "A" ... "F" | "a" ... "f" .

# Letters

Letter = { "A" ... "Z" | "a" ... "z" | "_" } .
LittleUValue = "\u" HexDigit HexDigit HexDigit HexDigit .
BigUValue    = "\U" HexDigit HexDigit HexDigit HexDigit
                    HexDigit HexDigit HexDigit HexDigit .
EscapeChar = "\" ( "a" | "b" | "f" | "n" | "r" | "t" | "v" | '\' | "'" | '"' ) .
PrintableASCIIChar = \* Any printable ASCII character *\

# Identifiers

Identifier     = Letter { Letter | DecimalDigit } .
IdentifierList = Identifier { "," Identifier } .
QualifiedIdent = ModuleName "." Identifier .

# Integer literals

IntLit     = DecimalLit | BinaryLit | OctalLit | HexLit .
DecimalLit = [ "10x" ] DecimalDigit { DecimalDigit } .
BinaryLit  = "2x" BinaryDigit { BinaryDigit } .
OctalLit   = "8x" OctalDigit { OctalDigit } .
HexLit     = "16x" HexDigit { HexDigit } .

# Floating-point literals

FloatLit = Decimals "." [ Decimals ] [ Exponent ] |
           Decimals Exponent |
           "." Decimals [ Exponent ] .
Decimals = DecimalDigit { DecimalDigit } .
Exponent = ( "e" | "E" ) [ "+" | "-" ] Decimals .

# Imaginary literals

ImaginaryLit = ( Decimals | FloatLit ) "i" .

# Char literals

CharLit = "'" ( PrintableASCIIChar | EscapeChar ) "'" | "0" ... "255" .

# String literals ??

StringLit                = RawStringLit | InterpretedStringLit |
                           RawHeredocStrLit | InterpretedHeredocStrLit .
RawStringLit             = "r'" { LittleUValue | BigUValue | PrintableASCIIChar | EscapeChar } "'" .
InterpretedStringLit     = '"' { LittleUValue | BigUValue | PrintableASCIIChar | EscapeChar } '"' .
RawHeredocStrLit         = "r'''" { LittleUValue | BigUValue | PrintableASCIIChar | EscapeChar } "'''" .
InterpretedHeredocStrLit = '"""' { LittleUValue | BigUValue | PrintableASCIIChar | EscapeChar } '"""' .
FormatSpecifier          = 

# Declaration

Declaration = TypeDecl | TypeDefn | FunctionDefn .

# TYPES

Type          = [ StorageClass ] [ TypeQualifier ] TypeName .
StorageClass  = "register" | "static" .
TypeQualifier = "const" | "volatile" | "restrict" | "atomic" | "const" "restrict" .
TypeName      = BoolType | CharType | NumericType | PointerType |
                ArrayType | StructType | UnionType | EnumType | TuppleType | FunctionType .

# Boolean types

BoolType = "bool" .

# Char type

CharType = "char" .

# Numeric types

NumericType = "byte" | "int" | "int8" | "int16" | "int32" | "int64" |
              "uint" | "uint8" | "uint16" | "uint32" | "uint64" |
              "float32" | "float64" | "float128" .

# Pointer types

PointerType = "ptr" : BaseType .
BaseType    = Type .

# Array types

ArrayType   = ElementType "[" ArrayLength "]" .
ElementType = Type .
ArrayLength = Expression .
/* pending array of pointers */

# Struct types

StructType = Identifier .

# Union types

UnionType = Identifier .

# Enumeration types

enumType  = Identifier .

# Tupple types

TuppleType = "(" FieldDecl ")" .
FieldDecl  = Type [ Identifier ] { "," Type [ Identifier ] } .

# Function types

FunctionType      = FuncSignature .
FuncSignature     = FuncParameterList [ "->" FuncResultList ] .
FuncParameterList = "(" Type [ Identifier ] { "," Type [ Identifier ] } ")" .
FuncResultList    = "(" Type [ Identifier ] { "," Type [ Identifier ] } ")" .

# TYPE DECLARATION

TypeDecl = StructDecl | UnionDecl | EnumDecl .

# Struct types

StructDecl = "struct" FieldDecl .
FieldDecl  = "{" "}" | Type IdentifierList .

# Union types

UnionDecl = "union" FieldDecl .
FieldDecl = "{" "}" | Type IdentifierList .

# Enumeration types

EnumDecl  = "enum" FieldDecl .
FieldDecl = "{" "}" | { Identifier [ TuppleType ] } .

# Type definition

TypeDefn = Type IdentifierList | TypeDecl IdentifierList

# Function definition

FunctionDefn = "def" FunctionName FunctionSignature FunctionBody .
FunctionName = Identifier .
FunctionBody = Block .

# Operators ?? = / ++ / --

expression = unary_expr | expression binary_op expression .
unary_expr = primary_expr | unary_op unary_expr .

binary_op  = arith_op | rel_op | shift_op | logical_op | bit_op .
arith_op   = "+" | "-" | "*" | "/" | "%" .
rel_op     = "==" | "!=" | "<" | "<=" | ">" | ">=" .
shift_op   = ">>" | "<<" .
logical_op = "||" | "&&" .
bit_op     = "&" | "|" | "^" | "&^" .
unary_op   = "+" | "-" | "!" | "~" | "*" | "@" .

# Statements

Statement =	Declaration | LabelStmt |
            EmptyStmt | ExpressionStmt | IncDecStmt | Assignment |
            ReturnStmt | BreakStmt | ContinueStmt | GotoStmt |
            Block | IfStmt | SwitchStmt | ForStmt |
            DeferStmt .

# Empty statements

EmptyStmt = .

# Labeled statements

LabelStmt = Label ":" Statement .
Label     = Identifier .

# Expression statements

ExpressionStmt = Expression .

# IncDec statements

IncDecStmt = Expression ( "++" | "--" ) .

# Assignments

Assignment = ExpressionList AssignOp ExpressionList .
AssignOp = [ AddOp | MulOp ] "=" .

# If statements

IfStmt = "if" Expression Block [ "else" ( IfStmt | Block ) ] .

# Switch statements

SwitchStmt = "switch" [ Expression ] CaseClause .
CaseClause = SwitchCase ":" StatementList .
SwitchCase = "case" ExpressionList | "default" .

# For statements

ForStmt   = "for" ForClause Block .
ForClause = [ InitStmt ] ";" [ Condition ] ";" [ PostStmt ] .
InitStmt  = SimpleStmt .
Condition = Expression .
PostStmt  = SimpleStmt . <<<<

# While statements

WhileStmt = "while" Condition Block .
Condition = Expression .

# Do-while statements

DoWhileStmt = "do" Block "while" Condition .
Condition   = Expression .

# Return statements

ReturnStmt = "return" [ ExpressionList ] .

# Break statements

BreakStmt = "break" [ Label ] .

# Continue statements

ContinueStmt = "continue" [ Label ] .

# Goto statements

GotoStmt = "goto" Label .

# Defer statements

DeferStmt = "defer" Expression .

# Built-in functions

<<<

# Modules declaration

ModuleDecl = "module" ModuleName ModuleBody
ModuleName = identifier { "::" identifier }
ModuleBody = Declaration | Function

# Generics

<<<

# Import declarations

ImportDecl = "import" [ ModuleName "from" ] ImportPath [ "as" import ] .
ImportPath = string_lit .


# TODO

Generics
Attributes
Access modifiers
Operator overloading
Struct ... methods
Type methods
Variable arguments
nil
Safe navigation operator
Nullable types