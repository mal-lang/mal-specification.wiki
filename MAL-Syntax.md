# Language Constituents

The following are commonly used keywords in writing MAL specification:
* **category** Similar to a package in Java. A category consists of one or more assets. The category does not bear semantics, it is only there to enable structure for the language developer. 

* **asset** Similar to a class in Java. An asset could represent physical objects (e.g., a network router) or logical objects (e.g., Credentials, or a Network Service). When the MAL compiler generates the Java code from the MAL specifications, an 
asset is translated into a java class.

* **abstractAsset** Similar to asset, however, it refers to an asset which need not have a class but its properties are inherited by its children. So, in Java generated code, an abstract asset will not have a class, and its properties are included in each child asset.

* **extends** Similar to inheritance in Java. A extended asset inherits attack steps and defense steps from its parent asset. Also the asset associations are inherited by its extended assets (e.g. we don't need to create the association for an extended asset X1 to another asset X2, if its parent asset X is already associated with X2.).

* **info** This keyword is used in MAL to provide information for users (not MAL writers) about the asset and/or the associated attack step and defense mechanism.

* **rationale** This keyword is used by developers of MAL specification. It tells MAL writers why the attack step is used and other related information.

* **association** Association is similar to UML association. It is a connection between two assets, and the name of the association is written near the asset. The multiplicity of a composite association can be [1..1], [1..*] or [*..*] on the composite end.

# Basic MAL Example
```
category User {
    asset UserAccount {
        | impersonate
            -> compromise
        | compromise 
            -> computer.stealSecret
    }
}
category Hardware {
    asset Computer {
        & compromise
            -> communicate,
                folder.subFolder+.accessFolder
        | communicate
            -> connect
        | authenticate
            -> compromise
        | vulnerability
            -> compromise
        & access
            -> compromise
        | connect
            -> access
        | stealSecret
            -> compromise
        | firewallBypass
            -> firewall.bypass
        E firewall
            <- firewall
            -> access
    }
    asset Firewall {
        & bypass [probability]
            -> computer.access
        # protected
            -> bypass
    }
    asset Folder {
        | accessFolder
            -> findCredentials
        | findCredentials
    }
}

associations {
    Computer [studentComputer] 1-* <-- Use --> 1 [student] UserAccount
    Computer [teacherComputer] 1 <-- Use --> 1 [teacher] UserAccount
    Computer [computer] 1-* <-- Use --> 1-* [person] UserAccount
    Computer [computer] * <-- Protect --> 1 [firewall] Firewall
    Computer [computer] * <-- Contains --> * [folder] Folder
    Folder [folder] 1 <-- Contains --> * [subFolder] Folder
}
```
