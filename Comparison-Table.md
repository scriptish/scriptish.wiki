A feature comparison table for different user script engines.

<table border="1">
<thead align="center">
<td>Feature</td>
<td colspan="3">Google Chrome</td>
<td colspan="2">Firefox</td>
</thead>
<tr>
<td>&nbsp;</td>
<td><a href="http://www.chromium.org/developers/design-documents/user-scripts">Google Chrome</a></td>
<td><a href="http://code.google.com/p/tampermonkey/">Tampermonkey</a></td>
<td><a href="http://github.com/BlankCanvas/Script-Handler">Black Canvas</a></td>
<td><a href="http://github.com/greasemonkey/greasemonkey">Greasemonkey</a></td>
<td><a href="http://github.com/erikvold/scriptish">Scriptish</a></td>
</tr>
<tr>
<td>@id</td>
<td>0</td>
<td>0</td>
<td> </td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>@name</td>
<td>1</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>@namespace</td>
<td>1</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>@author</td>
<td>0</td>
<td>1</td>
<td> </td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>@contributor</td>
<td>0</td>
<td>0</td>
<td> </td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>@version</td>
<td>1</td>
<td>1</td>
<td> </td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>@description</td>
<td>1</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>@homepage(URL)?</td>
<td>0</td>
<td>0</td>
<td> </td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>@updateURL</td>
<td>0</td>
<td>0</td>
<td> </td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>@icon(URL)?</td>
<td>0</td>
<td>0</td>
<td> </td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>@screenshot</td>
<td>0</td>
<td>0</td>
<td> </td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>@run-at</td>
<td>1</td>
<td>0</td>
<td> </td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>@include</td>
<td>1</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>@match</td>
<td>1</td>
<td>0</td>
<td> </td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>@exclude</td>
<td>1</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>@delay</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>@resource</td>
<td>0</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>@require</td>
<td>0</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>@jsversion</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>@noframes</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>@unwrap</td>
<td>X</td>
<td>0</td>
<td> </td>
<td>1</td>
<td>X</td>
</tr>
<tr>
<td>GM_deleteValue</td>
<td>0</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>GM_getValue</td>
<td>0</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>GM_listValues</td>
<td>0</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>GM_setValue</td>
<td>0</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>GM_getResourceText</td>
<td>0</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>GM_getResourceURL</td>
<td>0</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>GM_worker</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>GM_log</td>
<td></td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>GM_notification</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>GM_openInTab</td>
<td>0</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>GM_registerMenuCommand</td>
<td>0</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>GM_setClipboard</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>GM_xmlhttpRequest</td>
<td>0</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>GM_addStyle</td>
<td>1</td>
<td>1</td>
<td> </td>
<td>1</td>
<td>1</td>
</tr>
</table>