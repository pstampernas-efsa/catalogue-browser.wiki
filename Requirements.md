![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

* **EFSA folder**:
Create a local folder named 'EFSA'
in the main directory of the C drive.
The Catalogue browser installation files
will be stored here (_C:\\EFSA_)
* **Installer**:
Download the appropriate Catalogue Browser zip file
for your operating system
 (check [**here**](https://support.microsoft.com/en-us/help/827218/how-to-determine-whether-a-computer-is-running-a-32-bit-version-or-64))
  * [**32-bit Operating system**](https://github.com/openefsa/external-installer/releases/latest/download/EFSA-catalogues-browser-installer-win-32bit.zip)
  * [**64-bit Operating system**](https://github.com/openefsa/external-installer/releases/latest/download/EFSA-catalogues-browser-installer-win-64bit.zip)
  * Once the download completes, the file extraction will create a sub-folder
  named `EFSA-catalogues-browser-installer-win-32bit` or
  `EFSA-catalogues-browser-installer-win-64bit`,
  depending on the downloaded version.
* **Java SE Runtime Environment**:
Download the appropriate Java SE Runtime Environment 8u221 (JRE)
based on your operating system (32-bit or 64bit).
  * Open the [**Oracle create account**](https://profile.oracle.com/myprofile/account/create-account.jspx) webpage,
  to create an Oracle account and log in.
  <p>
    <img src="images/create-your-oracle-account.png" alt="Create your Oracle Account"/>
  </p>
  * Next, navigate to the
  [Java SE 8 Archive Downloads (JDK 8u211 and later)](https://www.oracle.com/java/technologies/javase/javase8u211-later-archive-downloads.html)
  * Search inside the page for the
  `Java SE Runtime Environment 8u221`   
  <p>
    <img src="images/oracle-jre-8u221-download_Marked.png" alt="Oracle JRE 8u221 download"/>
  </p>
  * Once you find it, download the appropriate version
    * **32-bit** `jre-8u221-windows-i586.tar.gz`
    * **64-bit** `jre-8u221-windows-x64.tar.gz`
  * Accept the license agreement
  <p>
    <img src="images/oracle-jre-8u221-download-license-lightbox_Marked.png" alt="Oracle JRE 8u221 download - Licenese Agreement"/>
  </p>
  * If the webpage prompts you to enter your credentials, do so.
  The download should start, afterwards, automatically.
  * Copy the file
  from the folder where you downloaded it,
  into your EFSA Catalogue Browser folder.
  <p>
    <img src="images/efsa-catalogue-browser-installer-win-64bit-jre-tar-gz_Marked.png" alt="JRE compressed file in CB folder"/>
  </p>
  * Using a file extraction program (WinRAR, 7zip, etc.),
    * Extract the contents of the file you downloaded
      * `jre-8u221-windows-i586.tar.gz` or
      * `jre-8u221-windows-x64.tar.gz`
      <p>
        <img src="images/efsa-catalogue-browser-installer-win-64bit-jre-tar-gz-extract-here.png" alt="Extract tar.gz to foler"/>
      </p>
      * The extraction process will create a `.tar` file
    * Again, use the extraction program on the `.tar` file
    and extract its contents
    <p>
      <img src="images/efsa-catalogue-browser-installer-win-64bit-jre-tar-extract-here.png" alt="Extract tar to folder"/>
    </p>

        * This will generate a folder named `jre1.8.0_221`
        <p>
          <img src="images/efsa-catalogue-browser-installer-win-64bit-jre.png" alt="JRE 64-bit folder"/>
        </p>
        * If you downloaded the 32-bit version,
        rename the folder to `jre1.8.0_221_x86`
        <p>
          <img src="images/efsa-catalogue-browser-installer-win-32bit-jre.png" alt="JRE 32-bit folder"/>
        </p>
* **File extraction program**:
Required to extract the content of
the Catalogue browser software and
Java SE file,
named
  * *jre-8u221-windows-i586.tar.gz* or
  * *jre-8u221-windows-x64.tar.gz*
  (e.g. 7zip, WinRAR etc.)
* **Internet connection**:
Required to allow the software
to scan for updates and
to connect with EFSA’s catalogues.


<p align="right">
   <a href="General-Tips">Next</a>
</p>
<p align="right">
   <a href="Home">Previous</a>
</p>
