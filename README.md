Another repro of https://github.com/pnpm/pnpm/issues/9900:

Using pnpm@10.23.0, observe that works as expected:

```sh
pnpm update --recursive
```

<details>
<summary>Diff of <code>pnpm-lock.yaml</code></summary>

```diff
diff --git a/pnpm-lock.yaml b/pnpm-lock.yaml
index 531b052..21bc7fe 100644
--- a/pnpm-lock.yaml
+++ b/pnpm-lock.yaml
@@ -7,8 +7,8 @@ settings:
 catalogs:
   default:
     react-dom:
-      specifier: ^19.0.0
-      version: 19.0.0
+      specifier: ^19.2.3
+      version: 19.2.3
 
 importers:
 
@@ -18,40 +18,40 @@ importers:
     dependencies:
       react:
         specifier: ^19.0.0
-        version: 19.0.0
+        version: 19.2.3
       react-dom:
         specifier: 'catalog:'
-        version: 19.0.0(react@19.0.0)
+        version: 19.2.3(react@19.2.3)
       react-is:
         specifier: 19.0.0
         version: 19.0.0
 
 packages:
 
-  react-dom@19.0.0:
-    resolution: {integrity: sha512-4GV5sHFG0e/0AD4X+ySy6UJd3jVl1iNsNHdpad0qhABJ11twS3TTBnseqsKurKcsNqCEFeGL3uLpVChpIO3QfQ==}
+  react-dom@19.2.3:
+    resolution: {integrity: sha512-yELu4WmLPw5Mr/lmeEpox5rw3RETacE++JgHqQzd2dg+YbJuat3jH4ingc+WPZhxaoFzdv9y33G+F7Nl5O0GBg==}
     peerDependencies:
-      react: ^19.0.0
+      react: ^19.2.3
 
   react-is@19.0.0:
     resolution: {integrity: sha512-H91OHcwjZsbq3ClIDHMzBShc1rotbfACdWENsmEf0IFvZ3FgGPtdHMcsv45bQ1hAbgdfiA8SnxTKfDS+x/8m2g==}
 
-  react@19.0.0:
-    resolution: {integrity: sha512-V8AVnmPIICiWpGfm6GLzCR/W5FXLchHop40W4nXBmdlEceh16rCN8O8LNWm5bh5XUX91fh7KpA+W0TgMKmgTpQ==}
+  react@19.2.3:
+    resolution: {integrity: sha512-Ku/hhYbVjOQnXDZFv2+RibmLFGwFdeeKHFcOTlrt7xplBnya5OGn/hIRDsqDiSUcfORsDC7MPxwork8jBwsIWA==}
     engines: {node: '>=0.10.0'}
 
-  scheduler@0.25.0:
-    resolution: {integrity: sha512-xFVuu11jh+xcO7JOAGJNOXld8/TcEHK/4CituBUeUb5hqxJLj9YuemAEuvm9gQ/+pgXYfbQuqAkiYu+u7YEsNA==}
+  scheduler@0.27.0:
+    resolution: {integrity: sha512-eNv+WrVbKu1f3vbYJT/xtiF5syA5HPIMtf9IgY/nKg0sWqzAUEvqY/xm7OcZc/qafLx/iO9FgOmeSAp4v5ti/Q==}
 
 snapshots:
 
-  react-dom@19.0.0(react@19.0.0):
+  react-dom@19.2.3(react@19.2.3):
     dependencies:
-      react: 19.0.0
-      scheduler: 0.25.0
+      react: 19.2.3
+      scheduler: 0.27.0
 
   react-is@19.0.0: {}
 
-  react@19.0.0: {}
+  react@19.2.3: {}
 
-  scheduler@0.25.0: {}
+  scheduler@0.27.0: {}
```

</details>

However, adding the `--latest` flag causes `peerDependencies` to be missed. This happens regardless of whether the `catalog:` protocol is used.

```sh
pnpm update --recursive --latest
```

<details>
<summary>Diff of <code>pnpm-lock.yaml</code></summary>

```diff
diff --git a/pnpm-lock.yaml b/pnpm-lock.yaml
index 531b052..1060641 100644
--- a/pnpm-lock.yaml
+++ b/pnpm-lock.yaml
@@ -4,12 +4,6 @@ settings:
   autoInstallPeers: true
   excludeLinksFromLockfile: false
 
-catalogs:
-  default:
-    react-dom:
-      specifier: ^19.0.0
-      version: 19.0.0
-
 importers:
 
   .: {}
@@ -23,8 +17,8 @@ importers:
         specifier: 'catalog:'
         version: 19.0.0(react@19.0.0)
       react-is:
-        specifier: 19.0.0
-        version: 19.0.0
+        specifier: 19.2.3
+        version: 19.2.3
 
 packages:
 
@@ -33,8 +27,8 @@ packages:
     peerDependencies:
       react: ^19.0.0
 
-  react-is@19.0.0:
-    resolution: {integrity: sha512-H91OHcwjZsbq3ClIDHMzBShc1rotbfACdWENsmEf0IFvZ3FgGPtdHMcsv45bQ1hAbgdfiA8SnxTKfDS+x/8m2g==}
+  react-is@19.2.3:
+    resolution: {integrity: sha512-qJNJfu81ByyabuG7hPFEbXqNcWSU3+eVus+KJs+0ncpGfMyYdvSmxiJxbWR65lYi1I+/0HBcliO029gc4F+PnA==}
 
   react@19.0.0:
     resolution: {integrity: sha512-V8AVnmPIICiWpGfm6GLzCR/W5FXLchHop40W4nXBmdlEceh16rCN8O8LNWm5bh5XUX91fh7KpA+W0TgMKmgTpQ==}
@@ -50,7 +44,7 @@ snapshots:
       react: 19.0.0
       scheduler: 0.25.0
 
-  react-is@19.0.0: {}
+  react-is@19.2.3: {}
 
   react@19.0.0: {}
```

</details>
