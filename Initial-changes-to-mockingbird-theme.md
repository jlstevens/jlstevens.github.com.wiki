```diff
diff --git a/static/css/screen.css b/static/css/screen.css
index 09676ac..cde6191 100644
--- a/static/css/screen.css
+++ b/static/css/screen.css
@@ -56,7 +56,7 @@ body {
 	color: #444;
 	}
 #header, #wrapper, #controls ul {
-	width: 750px;
+	width: 75%;
 	margin: 0 0 0 185px;
 	padding: 0 20px;
 	}
diff --git a/templates/article.html b/templates/article.html
index c6a6421..d7ad09a 100644
--- a/templates/article.html
+++ b/templates/article.html
@@ -2,5 +2,5 @@
 
 {% block title %}{{ SITENAME }} &middot; {{ article.title }}{% endblock %}
 {% block content %}
-{% include "article_stub.html" %}
+{% include "article_content.html" %}
 {% endblock %}
diff --git a/templates/article_stub.html b/templates/article_stub.html
index 518c57b..ae1727a 100644
--- a/templates/article_stub.html
+++ b/templates/article_stub.html
@@ -10,7 +10,7 @@
                     </h2>
                     {% endif %}
 
-                    {{ article.content }}
+                    {{ article.summary }}
 
                     <div class="clear"></div>
                     <div class="info">
diff --git a/templates/base.html b/templates/base.html
index c4e5935..f0e8d16 100644
--- a/templates/base.html
+++ b/templates/base.html
@@ -53,9 +53,7 @@
                 <div class="clear"></div>
                 <div id="footer">
                     <p>
-                    Mockingbird theme by <a href="http://nevanscott.com/">Nevan Scott</a>
-                    &middot;
-                    <a class="atom" href="{{ FEED_DOMAIN }}/{{ FEED_ALL_ATOM }}">Feed</a>
+                    Adapted mockingbird theme using Pelican.
                 </div>
             </div>
             <div class="clear"></div>

```
