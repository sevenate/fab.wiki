=== Fix IE vertical scroll bar visibility ===
For //html// and //body// tags change css property //overflow// value from default **auto** to **hidden** ([[http://forums.silverlight.net/forums/p/88021/265858.aspx|source]])

=== Silverlight Navigation ===

HTML page that host silverlight should have the following:

{{{
#!html
<!-- Last one in head tag-->
<script src="Scripts/MicrosoftAjax.js" type="text/javascript"></script>
}}}

{{{
#!html

<!-- ... Right after the object tag -->
<iframe id="_sl_historyFrame" style='visibility:hidden;height:0px;width:0px;border:0px'>
</iframe>
}}}
