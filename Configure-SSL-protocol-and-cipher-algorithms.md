Usual SSL protocols include SSLv2, SSLv3, TLS and TLSv1. For security reason, SSLvX should be avoided and disabled.  Starting from CXF 3.0.4, client cannot use SSLv3 anymore.  For server, TLS is the default and SSLv3 must be explicitly configured if it is to be allowed.  The way to configure it is using <tlsServerParameters> under <engine>:

<engine>

    <tlsServerParameters>

        <secureSocketProtocol>SSLv3</secureSocketProtocol>

   </tlsServerParameters>

</engine>



One can use the <cipherSuitesFilter> to include/exclude cipher algorithms.  The rules are: if this element is not specified, a default set of cipher algorithms are used.  If the element is specified, then all algorithms are disabled first then only those explicitly specified are allowed.  For example:

<cipherSuitesFilter>

    <include>.*_WITH_AES_.*</include>

    <exclude>.*_DH_anon_.*</exclude>

</cipherSuitesFilter>

allows all cipher suites whose standard name contains  '_WITH_AES_' as a substring (note the use of RegEx) except those also containing '_DH_anon_'.  The <exclude> is for tightening the overgenerous <include> due to the RegEx.



The standard Java JDK/JRE only include strong but limited encryption cipher algorithms (usually up to 128 bits) for export control.  If we need to use stronger encryption (e.g. 256 bits AES), we need to download and install Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files 8.  The readme file in the download explains how to install it - basically copying the included jar files to the JAVA_HOME/jre/lib/security folder. 