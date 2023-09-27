# # 2309-Powershell-String

## ## overview
- String is a series of letters, which is provided on .NET Framework as a System.String object.

```powershell
---powershell
PS G:\workspace\pwsh-scripting> "".GetType().Fullname
System.String
---
```

## ## references
- Everything you wanted to know about variable substitution in strings
  + https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-string-substitutions?view=powershell-7.3


## ## basic operation
### ### variables and definition

```powershell
---powershell
PS G:\workspace\pwsh-scripting> $str = "hello, world"
PS G:\workspace\pwsh-scripting> $str
hello, world
PS G:\workspace\pwsh-scripting> $str.Length
12
-----
```

### ### concatenation
```powershell
---
PS G:\workspace\pwsh-scripting> $name = "powershell"
PS G:\workspace\pwsh-scripting> $msg = "Hello" + $name
PS G:\workspace\pwsh-scripting> $msg
Hellopowershell
---
```

### ### variable substitution

```powershell
---
PS G:\workspace\pwsh-scripting> "Hello, ${name}!!"
Hello, powershell!!
PS G:\workspace\pwsh-scripting> 'Hello, ${name}!!'
Hello, ${name}!!
---
```

#### #### Command Substitution, Command execution


### ### formatting
```powershell
---
PS G:\workspace\pwsh-scripting> "Hello, {0},{1} !!" -f $name, "scripting"
Hello, powershell,scripting !!

PS G:\workspace\pwsh-scripting> [string]::Format("Hello, {0} {1}!!", $name, "scripting")
Hello, powershell scripting!!
---
```

### ### Advanced formatting

### ### herestrings

### ### 

## ## help

```powershell
---
PS G:\workspace\pwsh-scripting> help about_*string*
PS G:\workspace\pwsh-scripting> help about_*char*

Name                              Category  Module                    Synopsis
----                              --------  ------                    --------
about_Character_Encoding          HelpFile
about_Special_Characters          HelpFile

---
```

## Cmdlet

```powershell
---
PS G:\workspace\pwsh-scripting> gcm -Noun String*

CommandType     Name                                               Version    Source
-----------     ----                                               -------    ------
Function        Convert-String                                     1.0        Microsoft.PowerShell.U…
Function        ConvertFrom-String                                 1.0        Microsoft.PowerShell.U…
Cmdlet          Convert-String                                     3.1.0.0    Microsoft.PowerShell.U…
Cmdlet          ConvertFrom-String                                 3.1.0.0    Microsoft.PowerShell.U…
Cmdlet          ConvertFrom-StringData                             7.0.0.0    Microsoft.PowerShell.U…
Cmdlet          Join-String                                        7.0.0.0    Microsoft.PowerShell.U…
Cmdlet          Out-String                                         7.0.0.0    Microsoft.PowerShell.U…
Cmdlet          Select-String                                      7.0.0.0    Microsoft.PowerShell.U…
---
```

## Static Methods

```powershell
---
PS G:\workspace\pwsh-scripting> [string] |  get-member -static

   TypeName: System.String

Name               MemberType Definition
----               ---------- ----------
Compare            Method     static int Compare(string strA, string strB), static int Compare(strin…
CompareOrdinal     Method     static int CompareOrdinal(string strA, string strB), static int Compar…
Concat             Method     static string Concat(System.Object arg0), static string Concat(System.…
Copy               Method     static string Copy(string str)
Create             Method     static string Create[TState](int length, TState state, System.Buffers.…
Equals             Method     static bool Equals(string a, string b), static bool Equals(string a, s…
Format             Method     static string Format(string format, System.Object arg0), static string…
GetHashCode        Method     static int GetHashCode(System.ReadOnlySpan[char] value), static int Ge…
Intern             Method     static string Intern(string str)
IsInterned         Method     static string IsInterned(string str)
IsNullOrEmpty      Method     static bool IsNullOrEmpty(string value)
IsNullOrWhiteSpace Method     static bool IsNullOrWhiteSpace(string value)
Join               Method     static string Join(char separator, Params string[] value), static stri…
new                Method     string new(char[] value), string new(char[] value, int startIndex, int…
ReferenceEquals    Method     static bool ReferenceEquals(System.Object objA, System.Object objB)
Empty              Property   static string Empty {get;}
---
```

## Instance Methods

```powershell
---
PS G:\workspace\pwsh-scripting> "" | gm -MemberType Method

   TypeName: System.String

Name                 MemberType Definition
----                 ---------- ----------
Clone                Method     System.Object Clone(), System.Object ICloneable.Clone()
CompareTo            Method     int CompareTo(System.Object value), int CompareTo(string strB), int …
Contains             Method     bool Contains(string value), bool Contains(string value, System.Stri…
CopyTo               Method     void CopyTo(int sourceIndex, char[] destination, int destinationInde…
EndsWith             Method     bool EndsWith(string value), bool EndsWith(string value, System.Stri…
EnumerateRunes       Method     System.Text.StringRuneEnumerator EnumerateRunes()
Equals               Method     bool Equals(System.Object obj), bool Equals(string value), bool Equa…
GetEnumerator        Method     System.CharEnumerator GetEnumerator(), System.Collections.IEnumerato…
GetHashCode          Method     int GetHashCode(), int GetHashCode(System.StringComparison compariso…
GetPinnableReference Method     System.Char&, System.Private.CoreLib, Version=7.0.0.0, Culture=neutr…
GetType              Method     type GetType()
GetTypeCode          Method     System.TypeCode GetTypeCode(), System.TypeCode IConvertible.GetTypeC…
IndexOf              Method     int IndexOf(char value), int IndexOf(char value, int startIndex), in…
IndexOfAny           Method     int IndexOfAny(char[] anyOf), int IndexOfAny(char[] anyOf, int start…
Insert               Method     string Insert(int startIndex, string value)
IsNormalized         Method     bool IsNormalized(), bool IsNormalized(System.Text.NormalizationForm…
LastIndexOf          Method     int LastIndexOf(char value), int LastIndexOf(char value, int startIn…
LastIndexOfAny       Method     int LastIndexOfAny(char[] anyOf), int LastIndexOfAny(char[] anyOf, i…
Normalize            Method     string Normalize(), string Normalize(System.Text.NormalizationForm n…
PadLeft              Method     string PadLeft(int totalWidth), string PadLeft(int totalWidth, char …
PadRight             Method     string PadRight(int totalWidth), string PadRight(int totalWidth, cha…
Remove               Method     string Remove(int startIndex, int count), string Remove(int startInd…
Replace              Method     string Replace(string oldValue, string newValue, bool ignoreCase, cu…
ReplaceLineEndings   Method     string ReplaceLineEndings(), string ReplaceLineEndings(string replac…
Split                Method     string[] Split(char separator, System.StringSplitOptions options = S…
StartsWith           Method     bool StartsWith(string value), bool StartsWith(string value, System.…
Substring            Method     string Substring(int startIndex), string Substring(int startIndex, i…
ToBoolean            Method     bool IConvertible.ToBoolean(System.IFormatProvider provider)
ToByte               Method     byte IConvertible.ToByte(System.IFormatProvider provider)
ToChar               Method     char IConvertible.ToChar(System.IFormatProvider provider)
ToCharArray          Method     char[] ToCharArray(), char[] ToCharArray(int startIndex, int length)
ToDateTime           Method     datetime IConvertible.ToDateTime(System.IFormatProvider provider)
ToDecimal            Method     decimal IConvertible.ToDecimal(System.IFormatProvider provider)
ToDouble             Method     double IConvertible.ToDouble(System.IFormatProvider provider)
ToInt16              Method     short IConvertible.ToInt16(System.IFormatProvider provider)
ToInt32              Method     int IConvertible.ToInt32(System.IFormatProvider provider)
ToInt64              Method     long IConvertible.ToInt64(System.IFormatProvider provider)
ToLower              Method     string ToLower(), string ToLower(cultureinfo culture)
ToLowerInvariant     Method     string ToLowerInvariant()
ToSByte              Method     sbyte IConvertible.ToSByte(System.IFormatProvider provider)
ToSingle             Method     float IConvertible.ToSingle(System.IFormatProvider provider)
ToString             Method     string ToString(), string ToString(System.IFormatProvider provider),…
ToType               Method     System.Object IConvertible.ToType(type conversionType, System.IForma…
ToUInt16             Method     ushort IConvertible.ToUInt16(System.IFormatProvider provider)
ToUInt32             Method     uint IConvertible.ToUInt32(System.IFormatProvider provider)
ToUInt64             Method     ulong IConvertible.ToUInt64(System.IFormatProvider provider)
ToUpper              Method     string ToUpper(), string ToUpper(cultureinfo culture)
ToUpperInvariant     Method     string ToUpperInvariant()
Trim                 Method     string Trim(), string Trim(char trimChar), string Trim(Params char[]…
TrimEnd              Method     string TrimEnd(), string TrimEnd(char trimChar), string TrimEnd(Para…
TrimStart            Method     string TrimStart(), string TrimStart(char trimChar), string TrimStar…
TryCopyTo            Method     bool TryCopyTo(System.Span[char] destination)

---
```