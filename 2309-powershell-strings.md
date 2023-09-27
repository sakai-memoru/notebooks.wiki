# # 2309-Powershell-Hashtable

## overview
- Powershell Hashtable Methods and samples



## help

```powershell
PS G:\workspace\pwsh-scripting> help about_hash_Tables


ABOUT_HASH_TABLES


Short description

Describes how to create, use, and sort hashtables in PowerShell.


Long description

A hashtable, also known as a dictionary or associative array, is a compact
data structure that stores one or more key-value pairs. For example, a hash
table might contain a series of IP addresses and computer names, where the
IP addresses are the keys and the computer names are the values, or vice
versa.
```

## Static Methods

```powershell
PS G:\workspace\pwsh-scripting> [hashtable] | gm -static

   TypeName: System.Collections.Hashtable

Name            MemberType Definition
----            ---------- ----------
Equals          Method     static bool Equals(System.Object objA, System.Object objB)
new             Method     hashtable new(), hashtable new(int capacity), hashtable new(int capacity,…
ReferenceEquals Method     static bool ReferenceEquals(System.Object objA, System.Object objB)
Synchronized    Method     static hashtable Synchronized(hashtable table)
```

## Instance Methods

```powershell
PS G:\workspace\pwsh-scripting> @{} | gm -MemberType Method

   TypeName: System.Collections.Hashtable

Name              MemberType Definition
----              ---------- ----------
Add               Method     void Add(System.Object key, System.Object value), void IDictionary.Add(…
Clear             Method     void Clear(), void IDictionary.Clear()
Clone             Method     System.Object Clone(), System.Object ICloneable.Clone()
Contains          Method     bool Contains(System.Object key), bool IDictionary.Contains(System.Obje…
ContainsKey       Method     bool ContainsKey(System.Object key)
ContainsValue     Method     bool ContainsValue(System.Object value)
CopyTo            Method     void CopyTo(array array, int arrayIndex), void ICollection.CopyTo(array…
Equals            Method     bool Equals(System.Object obj)
GetEnumerator     Method     System.Collections.IDictionaryEnumerator GetEnumerator(), System.Collec…
GetHashCode       Method     int GetHashCode()
GetObjectData     Method     void GetObjectData(System.Runtime.Serialization.SerializationInfo info,…
GetType           Method     type GetType()
OnDeserialization Method     void OnDeserialization(System.Object sender), void IDeserializationCall…
Remove            Method     void Remove(System.Object key), void IDictionary.Remove(System.Object k…
ToString          Method     string ToString()

```
