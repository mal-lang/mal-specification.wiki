_This page contains MAL source code examples. For a syntax overview, see [MAL Syntax](https://github.com/mal-lang/mal-specification/wiki/MAL-Syntax#MAL-Symbols)._

# Table of contents
[Basic MAL Example](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#basic-mal-example)

[MAL Demonstrations](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#mal-demonstrations)

[- Language Constituents](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#language-constituents)

[-- Define](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#define)

[-- Include](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#include)

[-- Category](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#category)

[-- Asset](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#asset)

[-- Extends](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#extends)

[-- Abstract asset](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#abstract-asset)

[-- User info](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#user-info)

[-- Developer info](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#developer-info)

[-- Modeler info](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#modeler-info)

[-- Let](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#let)

[-- Association](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#association)



[- MAL Symbols](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#mal-symbols)

[-- Leads to (->)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#leads-to--)

[-- Append (+>)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#append-)

[-- Detector (!)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#detector-)

[-- OR-step (|)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#or-step-)

[-- AND-step (&)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#and-step-)

[-- Actions/effects (actions|effects)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#actions--effects-keyword-actioneffect)

[-- Defense (\#)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#defense-)

[-- Existence (E)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#existence-e)

[-- Non-existence (!E)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#non-existence-e)

[-- Require (<-)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#require--)

[-- TypeOf ([])](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#typeof-)

[-- Union (\\/)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#union)

[-- Intersection (/\\)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#intersection-)

[-- Difference (-)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#difference-)

[-- Collect operator (X.A)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#collect-operator-xa)

[-- Transitive operator (X*.A)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#transitive-operator-xa)

[-- Let substitution (X().A)](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#let-substitution-xa)

[-- Risk type](https://github.com/mal-lang/mal-specification/wiki/MAL-Code-Examples#risk-type)


# Basic MAL Example

MAL, like other languages, has its own syntax and alphabet of symbols. Each asset may have attack or defense steps, and can have associations between each other. The MAL symbols can be seen below. The associations between assets follow the structure of UML class diagrams, where associations are bound to roles with cardinalities.

```
category System {
    asset Computer {
        let allFolders = folder.subFolder*        

        | connect
            -> access
        E firewallExists
            <- firewall
            -> firewall.bypass
        E! noFirewall
            <- firewall
            -> firewallBypassed
        | firewallBypassed
            -> access
        | vulnerability
            -> compromise
        & access
            -> compromise
	& compromise
            ->  allFolders().accessFolder
                // Let substitution
    }
    asset Folder {
        | accessFolder
            -> stealSecrets
        | stealSecrets
    }
}

category Security {
    asset Firewall {
        & bypass [Bernoulli(0.2)]
            -> computer.firewallBypassed
        # hardened
            -> bypass
    }
}

associations {
    Computer [computers] * <-- Protect --> 0..1 [firewall] Firewall
    Computer [computer] * <-- Contains --> * [folder] Folder
    Folder [folder] 1 <-- Contains --> * [subFolder] Folder
}
```

# MAL Demonstrations
## Language Constituents
### Define
```
// Generic syntax
#key1: "value"

// Intuition
The ID "key1" contains the project-wide information "value"

// Example
#id: "com.code.example.MAL"
#version: "1.0.0"

//Interpretation
The name of the MAL project is MAL.example.code.com (reverse domain name notation). The current version of the language is 1.0.0.
```


### Include
```
// Simplified syntax
include "./my/spec.mal"

// Intuition
Include the source code of spec.mal in the current specification.

// Example
include "networking.mal"
include "systems/linux.mal

//Interpretation
Includes the source code from networking into the current specification. Additionally includes the source code in linux.mal found under the systems directory relative to the current specification. It is now possible to reference assets and attack steps of both networking.mal and linux.mal.
```


### Category
```
// Simplified syntax
category foo
{
[...]
}

// Intuition
Assets defined within the curly braces are categorized as foo.

// Example
category System
{
[...]
}

category Security
{
[...]
}

//Interpretation
Asset defined within the first category are classified as System assets. Assets defined within the second are classified as Security assets.
```

### Asset
```
// Simplified syntax
asset Foo
{
[...]
}

// Intuition
The MAL representation of a physical or logical object Foo.

// Example
asset Computer
{
[...]
}

asset Software
{
[...]
}

//Interpretation
Computer is the MAL representation of a physical computer system. Software is the MAL representation of executable applications.
```

### Extends
```
// Simplified syntax
asset Parent
{
[parent logic]
}

asset Child extends Parent
{
[parent + child logic]
}

// Intuition
The asset Child is a sub-class of Parent. Child additionally inherits the logic specified for its parent.

// Example
asset OperatingSystem
{
[OperatingSystem logic]
}

asset Linux
{
[OperatingSystem + Linux logic]
}

//Interpretation
Linux is a type of OperatingSystem. Therefore, what applies for generic OperatingSystems also applies to all instances of Linux systems in the language.
```

### Abstract asset
```
// Simplified syntax
abstract asset Foo
{
[Foo logic]
}

asset Bar extends Foo
{
[Foo + Bar logic]
}

// Intuition
The MAL representation of the object Foo, which cannot be instantiated. However, its sub-class Bar may be instantiated.

// Example
abstract asset OperatingSystem
{
[OperatingSystem logic]
}

asset Linux
{
[OperatingSystem + Linux logic]
}

//Interpretation
The language contains logic for generic operating systems. However, only concrete sub-classes, like Linux, may be instantiated.
```

### User info
```
// Simplified syntax
asset Foo
  user info: "Hello"
{
  | bar
    user info: "World"
}

// Intuition
"Hello" is information for end users regarding Foo. "World" is end user information regarding the attack step bar in asset Foo.

// Example
asset Software
  user info: Software represents application running on your computer systems.
{
  | attack
    user info: Software can be attacked in multiple ways, which leads to undesirable consequences.
}

//Interpretation
Asset level user information can provide a description of what the asset corresponds to in reality. Logic level user information can explain what the step means.
```

### Developer info
```
// Simplified syntax
asset Foo
  developer info: "Hello"
{
  | bar
    developer info: "World"
}

// Intuition
"Hello" is information for other MAL developers regarding Foo. "World" is developer information regarding the attack step bar in asset Foo.

// Example
asset Software
  developer info: We do not model specific software at this point in time. Instantiate as needed.
{
  | attack
    developer info: Stub logic until a vulnerability specification is developed.
}

//Interpretation
Asset level developer information can, for example, explain why an asset is needed or if other assumptions have been made. Logic level developer information can, for example, explain why a step is necessary when it is not apparent.
```

### Modeler info
```
// Simplified syntax
asset Foo
  modeler info: "Hello"
{
  | bar
    modeler info: "World"
}

// Intuition
"Hello" is information for parser developers or modelers regarding Foo. "World" is parser/modeler information regarding the attack step bar in asset Foo.

// Example
asset Software
  developer info: Give appropriate names during parsing.
{
  | attack
    developer info: Reached from associated vulnerabilities. Attach to Software during parsing based on vulnerability scanner output.
}

//Interpretation
Asset level modeler information can, for example, explain how the asset should be treated during the parsing process. Logic level developer information can, for example, explain assumptions made by the MAL developers regarding parsing contra language responsibilities.
```

### Let
```
// Simplified syntax
let name  = foo \/ bar

// Intuition
The union of all assets foo and bar is given the label name.

// Example
asset Computer
{
  let components = software \/ hardware
}

//Interpretation
The name components can be used to refer to the union of software and hardware assets associated with any given instance of Computer.
```

### Association
```
// Simplified syntax
Asset1 [foo] * <-- connects --> * [bar] Asset2

// Intuition
Any number of Asset1 instantiations can be connected to any number of Asset2 instantiations. Inline references from Asset1 to Asset2 use the name bar. Conversely, Asset2 refers to Asset1 with the name foo.

// Example
Computer [host] 1 <-- runs --> 1-* [os] OperatingSystem

//Interpretation
One Computer must be associated with at least one type of operating system. References from Computer assets to its associated OperatingSystem assets use the format 'os.attackStep'. Reverse references from OperatingSystem assets to the underling Computer use the format 'host.attackStep'.
```



## MAL Symbols
### Leads to (->)
```
// Simplified syntax
| step1
   -> step2,
      step3

// Intuition
If step 1 is reached, then, this leads to the subsequent steps 2 and 3.

// Example
| authenticate
  -> readData,
     writeData,
     deleteData

//Interpretation
If the attacker gains authenticated access, they can now attempt to read, write, and delete data as a result.
```

### Append (+>)
```
// Simplified syntax
asset Parent
{
  | step1
    -> foo
}

asset Child extends Parent
{
  | step1
    +> [foo,] // 'foo,' is implicit.
       bar
}
// Intuition
The element step1 is defined multiple times in the inheritance hierarchy. Rather than overriding the Parent logic, add any new logic from Child to the pre-existing logic.

// Example
asset OperatingSystem
{
  | spyware
    -> logKeystrokes
}

asset Linux
{
  | spyware
    +> readBashHistory
}

//Interpretation
If a system is infected with spyware, the user's keystrokes may be logged. Additionally, it is assumed that spyware might both log keystrokes and read the Bash history file on Linux systems.
```

### Detector (!)

```
// Simplified syntax
asset AssetA
{
  | step
    ! detectorName (associated_item.step contextLabel) [tpr: 0.9, fpr: 0.01] 
    -> associated_item.step
}

asset AssetB
{
  | step
}
// Intuition
The detector maps an attack step to a log rule containing a name, a context and optionally true/false positive rates.
Detectors are relevant when [running simulations](https://github.com/mal-lang/mal-simulator/wiki/Actions-and-effects) which should generate logs.

// Example
asset Computer
{
  | hack
    -> os.hack
}

asset OS
{
  | hack
    ! OS_is_hacked (computer.hack on_computer) [tpr: 0.9, fpr: 0.02]
}

//Interpretation
If an OS is hacked, a log should be generated containing:
- name 'OS_is_hacked'
- context containing the Computer asset which was hacked
- The log has a true positive rate of 0.9 which means it will not be generated 10% of times it triggers
- The log has a false positive rate of 0.02 which means it will be generated 2% of times it is not triggered
```

### OR-step (|)
```
// Simplified syntax
| step1
  -> step3
| step2
  -> step3
| step3

// Intuition
Reaching either step1 or step2 is enough to reach step3.

// Example
| guessPassword
  -> authenticate
| stealPassword
  -> authenticate
| authenticate

//Interpretation
An attacker may either guess or steal a password to obtain authenticated access to some asset.
```

### AND-step (&)
```
// Simplified syntax
| step1
  -> step3
| step2
  -> step3
& step3

// Intuition
Reaching both step1 or step2 is required to reach step3.

// Example
| obtainPassword
  -> authenticate
| obtainMFAToken
  -> authenticate
& authenticate

//Interpretation
Attacking an asset with multi-factor authentication requires the attacker to obtain both the password and the additional code, e.g., produced by a separate authenticator or sent via text messages to a user.
```

### Actions / effects keyword (action|effect)

Every attack step (OR/AND) can be specified as an action or an effect.
Actions can be performed by an attacker, while effects follows automatically with their parents.

```
// Simplified syntax
& attemptStep1
  -> step1
| step1
  -> step2
& step2

// Intuition
Compromising `attemptStep1` also leads to `step1` being compromised 

```

### Defense (\#)
```
// Simplified syntax
# step1
 -> step2

// Intuition
If "step1" is done (enabled, implemented; imp(step1) = 1), then "step2" is not reachable by the attacker

// Example
# encrypted
 -> read

// Interpretation
If data is encrypted, then it cannot be read.
```

### Existence (E)
```
//Simplified syntax
E existenceCheck
 <- preconditions
 -> step1

// Intuition
If some preconditions for the existenceCheck are satisfied, then "step1" becomes reachable.

// Example
E hasCamera
 <- hardware[Camera]
 -> hijackCamera

// Interpretation
If the system, e.g. a laptop, has a built-in camera, then the camera asset be attacked.
```

### Non-existence (!E)
```
// Simplified syntax
!E nonExistenceCheck
 <- preconditions
 -> step1

// Intuition
If any preconditions for the nonExistenceCheck are NOT satisfied, then "step1" becomes reachable.

// Example:
!E noAntiMalwareInstalled
 <- applications[AntiMalware]
 -> infectWithMalware

// Interpretation:
If anti-malware software not present on a host system, then it can be infected with malware.
```

### Require (<-)
```
// Simplified syntax
E existenceCheck
 <- precondition1,
    precondition2
 -> step1
!E nonExistenceCheck
 <- preconditionA,
    preconditionB
 -> step2

// Intuition
Specifies all preconditions to check for existence and non-existence checks. Either precondition1 or precondition2 must exist to reach step1. Similarly, either preconditionA or preconditionB must NOT exist to reach step2.

// Example:
TODO

// Interpretation:
TODO
```

### TypeOf ([])
```
// Simplified syntax
| step1
  -> assets[Foo].bar

// Intuition
Designates a sub-class Foo of some associated asset to perform operations on.

// Example:
| attackLinux
  -> computers[LinuxMachine].attack

// Interpretation:
The step attackLinux only affects associated computers of the LinuxMachine sub-class.
```

### Union (\\/)
```
// Simplified syntax
foo \/ bar

// Intuition
Designates the union of the sets of associated assets designated by the roles foo and bar.

// Example:
| attackWindowsOrLinux
  -> computers[WindowsMachine] \/ computers[LinuxMachine]

// Interpretation
The step attackWindowsOrLinux affects all associated Windows and Linux machines.
```

### Intersection (/\\)
```
// Simplified syntax
foo /\ bar

// Intuition
Designates the intersection of the sets of associated assets designated by the roles foo and bar.

// Example
| attackWindowsAndLinux
  -> computers.operatingSystems[Windows] /\ computers.operatingSystems[Linux]

// Interpretation
The step attackWindowsAndLinux affects only the set of associated computers which has both Windows and Linux installed.
```

### Difference (-)
```
// Simplified syntax
foo - bar

// Intuition
Designates the intersection of the sets of associated assets designated by the roles foo and bar.

// Example
| attackWindowsNotLinux
  -> computers.operatingSystems[Windows] - computers.operatingSystems[Linux]

// Interpretation
The step attackWindowsNotLinux affects only the set of associated computers which has Windows, but not Linux, installed.
```

### Collect operator (X.A)
```
// Simplified syntax
foo.bar

// Intuition
Designates the all associated assets foo, then, the assets or elements bar.

// Example
Asset Computer
{
  operatingSystems.hack
}
// Interpretation
Refers to the attack step 'hack' for all operating systems associated with Computer assets.
```

### Transitive operator (X*.A)
```
// Simplified syntax
foo*.bar

// Intuition
Recursively follows foo until the end is reached, then, performs bar.

// Example
Asset Computer
{
  folders.subFolder*.access
}
// Interpretation
Refers to all folders associated with computer assets. Recursively follows all subFolder associations as far as possible, then, performs access.
```

### Let substitution (X().A)
```
// Simplified syntax
let foo = bar,
foo().step

// Intuition
Substitutes foo() with the contents of the corresponding let expression, i.e., foo().step = bar.step.

// Example
Asset Computer
{
  let allFolders = folders.subFolder*,
  allFolders().access
}
// Interpretation
Refers to all folders associated with computer assets. Recursively follows all subFolder associations as far as possible, then, performs access.
```

### Risk type
```
// Simplified syntax
| stepC {C}
| stepCI {C, I}
| stepCIA {C, I, A}

// Intuition
Reaching step C harms confidentiality. Reaching step CI harms confidentiality and integrity. Step CIA harms confidentiality, integrity, and availability.

// Example

asset Data {
  | readOnly {C}
  | readAndAppend {C, I}
  | fullAccess {C, I, A}

// Interpretation
Unauthorized reads harms confidentiality. Being able to append information harms the integrity of the data. Having full access potentially harms all security properties.
```

# Notes on how to devise a MAL language

The method of how to construct a domain specific MAL begins with a clear understanding of the system that one wants to model. It is important to spend time learning about the system, because being comfortable in the domain will make modeling of the language much easier. The domain can often be studied through research paper and literature. At other times it is useful to also consult experts and conduct interviews to ask any additional questions.  

After enough knowledge about the system is learnt, it is time to decide what the scope and resolution of the language should be. Modeling a system can easily become too complex if the scope is set too broad or too detailed. It is recommended to start with a smaller scope from the beginning and then broaden the scope as required with time. However, it is worth noting that there exists no inherent right or wrong here, it is all about what features and behaviour you want to capture for a given purpose and situation. 

Once the domain is well known and the scope is set, it is time to create the language. Begin by defining all the possible attack steps. After the attack steps are known, it is possible to define all the defences for these steps as well as their relationships.

It is important to thoroughly analyze each attack step in detail and find any potential defences as well as resulting new attack steps. A successful attack step may result in another attack step.  Also, there are situations where combined attack steps are required for a resulting attack step to be reached. All these relationships must be found and stated clearly. 