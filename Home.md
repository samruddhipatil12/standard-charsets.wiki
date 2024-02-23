# Standard Charsets 

  * Default Character encoding or Charset in Java is used by Java Virtual Machine (JVM) to convert bytes into a string of characters in the absence of 
    file.encoding java system property. 
  * The class Charset defines a set of standard encodings which every implementation of Java platform is mandated to support.
  * This includes US-ASCII, ISO-8859-1, UTF-8, and UTF-16 to name a few.

 ## Let's understand each Charsets : 
 
 1.UTF-8 : 

            UTF-8 (8-bit Unicode Transformation Format) is a variable-width character encoding capable of encoding all 1,112,064 valid character 
            code points in Unicode. It is widely used in web pages and as the default charset in many systems because of its efficiency and 
            compatibility with ASCII.


 2.UTF-16 :

            UTF-16 (16-bit Unicode Transformation Format) is another variable-width character encoding that represents Unicode characters using 16- 
            bit code units. It's commonly used in Java internally for representing strings.


 3.US-ASCII :

            US-ASCII (American Standard Code for Information Interchange) is a 7-bit character set that represents English characters and some 
            common symbols. It's a subset of ISO-8859-1.

 4.ISO-8859-1 : 

            ISO-8859-1 is a single-byte encoding that can represent the first 256 Unicode characters. It's primarily used for Western 
            European languages.


 5.UTF-16BE and UTF-16LE: 

                  These are variations of UTF-16 where the byte order is explicitly defined. "BE" stands for big-endian, where the most 
                  significant byte comes first, and "LE" stands for little-endian, where the least significant byte comes first.


 6.UTF-32: 

           UTF-32 (32-bit Unicode Transformation Format) is a fixed-width encoding where each character is represented by a 32-bit code unit. It's 
           not as commonly used as UTF-8 or UTF-16 due to its larger size.


           
