<table>
<tr> <td> File name </td> <td> Changes / purpose </td> </tr>
<tr> <td> cluster_status.php </td>
     <td> Provides the number of up, down, free, unknown and total nodes in json format </td> 
</tr>

**cluster_status.php**

Provides the number of up, down, free, unknown and total nodes in json format </td> 

**newproject.php3**

Changed to disallow new project creation on Nome and points the user to portal.nmc-probe.org for new project creation.

**nmc-logo.jpg lanl.jpg irhpitlogo.jpg PDL-logo.jpg ISTI-logo.jpg CMU_logo.jpg**

PRObE, NMC, CMU and LANL specific logos 

**index.php3**

Add some Nome / NMC specific language

**index-nonmain.html**

Added PRObE links

**overlay.nome.png fancy-header-nome.png fancy-sheader-nome.png**

Not used anywhere, but somebody added them at some point, so here they are. 

**newgroup.php3**

Redirect users to create new groups at https://portal.nmc-probe.org/newgroup.php3

**tbreport.php3**

Testbed reports. Does not exist in standard Emulab

**menu.php3**

Removed button for requesting a new account

**joinproject.php3**

Redirect users to join projects at https://portal.nmc-probe.org/joinproject.php3

**currentusage_dynamic.php3**

This is a symlink to currentusage.php3. If you set up a cronjob as follows:

```
0 * * * */10 /usr/local/bin/curl -s https://nome.nmc-probe.org/currentusage_dynamic.php3 > /usr/testbed/www/currentusage.php3
```

Then the current usage that is displayed on each page will be updated every 10 minutes, as opposed to every time a page is accessed.
