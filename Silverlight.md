# Fix IE vertical scroll bar visibility

For `html` and `body` tags change css property `overflow` value from default **auto** to **hidden**

[Source](http://forums.silverlight.net/forums/p/88021/265858.aspx)

# Silverlight Navigation

HTML page that host silverlight should have the following:

```html
<!-- Last one in head tag-->
<script src="Scripts/MicrosoftAjax.js" type="text/javascript"></script>
```

```html
<!-- ... Right after the object tag -->
<iframe id="_sl_historyFrame" style='visibility:hidden;height:0px;width:0px;border:0px'>
</iframe>
```

# MSBuilding Web Site Projects doesn’t Copy Silverlight XAP

Fix: add post-build task in Silverlight project:

```xml
<Target Name="AfterBuild">
    <Copy Condition="" SourceFiles="bin\Debug\SampleSilverlight.xap" DestinationFolder="..\SampleSilverlight.Web\ClientBin" />
</Target>
```

[Source](http://blogs.msdn.com/b/jamlew/archive/2009/11/02/msbuilding-web-site-projects-doesn-t-copy-silverlight-xap-and-how-to-fix-it.aspx)