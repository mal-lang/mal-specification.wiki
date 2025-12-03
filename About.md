# About MAL

IT systems are growing in complexity and the threat from cyberattacks is increasing. Threat modeling is a process that can be used to analyze potential attacks to IT systems in order to facilitate secure design. 

This wiki is the description and hands-on manual of the Meta Attack Language (MAL), which is a threat modeling language framework for the creation of domain specific languages (DSL). In brief, MAL combines probabilistic attack defense graphs with object oriented modeling.  By using MAL it is possible to automate the security analysis of modeled systems. MAL is developed at [KTH Royal Institute of Technology](https://www.kth.se/nse/research/software-systems-architecture-and-security/projects/mal-the-meta-attack-language-1.922174). Several  domain  specific  languages  have  been  built  in  MAL  serving  as  examples  of  how  a  language  can  be  built. In addition to the documentation found here, two academic papers ([[1]](https://doi.org/10.1145/3230833.3232799) and [[2]](https://doi.org/10.1016/j.cose.2023.103284)) also describes MAL. (Moreover, there exist a large number of other papers describing MAL-related work.) 

# Method of Creating a MAL

The method of how to construct a domain specific MAL begins with a clear understanding of the system that one wants to model. It is important to spend time learning about the system, because being comfortable in the domain will make modeling of the language much easier. The domain can often be studied through research paper and literature.  At other times it is useful to also consult experts and conduct interviews to ask any additional questions.  

After enough knowledge about the system is learnt, it is time to decide what the scope of the MAL should be. Modeling a system can easily become too complex if the scope is set too broad or too detailed. It is recommended to start with a smaller scope from the beginning and then broaden the scope as required with time.

Once the domain is well known and the scope is set, it is time to create the language. Begin by defining all the possible attack steps. After the attack steps are known, it is possible to define all the defences for these steps as well as their relationships.

It is important to thoroughly analyze each attack step in detail and find any potential defences as well as resulting new attack steps. A successful attack step may result in another attack step.  Also, there are situations where combined attack steps are required for a resulting attack step to be reached. All these relationships must be found and stated clearly. 