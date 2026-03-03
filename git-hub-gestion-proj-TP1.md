```stefan@Stefan:~/tp1_git$ git log -p
commit 99ee6729a1df2236d68dc29faf5d703193dc1748 (HEAD -> main)
Author: Stefan Troch <stefantroch@gmail.com>
Date:   Tue Mar 3 12:12:47 2026 +0100

    chore (maths): missing tests for add

    A new function was introduced in b8f7566 but the unittest were missings. This commit adds a way to test the code along with some tests for that function.
    To run the tests simply start maths.py right away instead of importing it. It exists with a non-zero status code and a message when a test break. It prints "ok" and exits with a zero status code when all tests passed.

diff --git a/maths.py b/maths.py
index be8431b..fdc6190 100644
--- a/maths.py
+++ b/maths.py
@@ -1,5 +1,12 @@


 def add(a,b):
-    """Compute the sum of two numbers"""
+
+  """Compute the sum of two numbers"""
     return a + b
+
+if __name__ =: '__main__':
+    assert add(1,2) ==3
+    assert add(1,0) ==1
+    assert add(-2,1) ==-1
+    print("ok")

commit fe155a48c4c6b249dfc2637af0fe72e33f0b5e15
Author: Stefan Troch <stefantroch@gmail.com>
Date:   Tue Mar 3 12:05:27 2026 +0100

    feat (maths): addition function

    The addition [1] is a mathematic operation where two numbers are added together.

    Closes: #25

    [1]: https://en.wikipedia.org/wiki/Addition

diff --git a/maths.py b/maths.py
new file mode 100644
index 0000000..be8431b
--- /dev/null
+++ b/maths.py
@@ -0,0 +1,5 @@
+
+
+def add(a,b):
+    """Compute the sum of two numbers"""
+    return a + b
:
commit 99ee6729a1df2236d68dc29faf5d703193dc1748 (HEAD -> main)
Author: Stefan Troch <stefantroch@gmail.com>
Date:   Tue Mar 3 12:12:47 2026 +0100

    chore (maths): missing tests for add

    A new function was introduced in b8f7566 but the unittest were missings. This commit adds a way to test the code along with some tests for that function.
    To run the tests simply start maths.py right away instead of importing it. It exists with a non-zero status code and a message when a test break. It prints "ok" and exits with a zero status code when all tests passed.

diff --git a/maths.py b/maths.py
index be8431b..fdc6190 100644
--- a/maths.py
+++ b/maths.py
@@ -1,5 +1,12 @@


 def add(a,b):
-    """Compute the sum of two numbers"""
+
+  """Compute the sum of two numbers"""
     return a + b
+
+if __name__ =: '__main__':
+    assert add(1,2) ==3
+    assert add(1,0) ==1
+    assert add(-2,1) ==-1
+    print("ok")

commit fe155a48c4c6b249dfc2637af0fe72e33f0b5e15
Author: Stefan Troch <stefantroch@gmail.com>
Date:   Tue Mar 3 12:05:27 2026 +0100

    feat (maths): addition function

    The addition [1] is a mathematic operation where two numbers are added together.

    Closes: #25

    [1]: https://en.wikipedia.org/wiki/Addition

diff --git a/maths.py b/maths.py
new file mode 100644
index 0000000..be8431b
--- /dev/null
+++ b/maths.py
@@ -0,0 +1,5 @@
+
+
+def add(a,b):
+    """Compute the sum of two numbers"""
+    return a + b

commit 495ac21f37dbb5fec61f3a5ed89ad820b06e3ab8
Author: Stefan Troch <stefantroch@gmail.com>
Date:   Tue Mar 3 12:01:38 2026 +0100

    doc (README) : title and summary

diff --git a/README.md b/README.md
new file mode 100644
index 0000000..5a1d672
--- /dev/null
+++ b/README.md
@@ -0,0 +1,4 @@
+teachin-git
+======
+
+Un projet qui sert de bac à sable pour s'entrainer à manipuler git et Github
(END)
```