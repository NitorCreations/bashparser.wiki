### Sample usage

```java
package com;

import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.nio.file.Paths;

import org.antlr.runtime.ANTLRInputStream;
import org.antlr.runtime.CommonTokenStream;
import org.antlr.runtime.RecognitionException;
import org.antlr.runtime.tree.TreeAdaptor;
import org.antlr.runtime.tree.TreeVisitor;
import org.antlr.runtime.tree.TreeVisitorAction;
import org.gentoo.libbash.java_libbashLexer;
import org.gentoo.libbash.java_libbashParser;

public class App {

	public static void main(String[] args)
			throws ClassNotFoundException, FileNotFoundException, IOException, RecognitionException {
		System.out.println(new App().getGreeting());

		ANTLRInputStream inputStream = new ANTLRInputStream(new FileInputStream(Paths.get("helloworld.sh").toFile()));
		CommonTokenStream tokenStream = new CommonTokenStream(new java_libbashLexer(inputStream));
		java_libbashParser p = new java_libbashParser(tokenStream);

		TreeAdaptor treeAdaptor = p.getTreeAdaptor();
		TreeVisitor v = new TreeVisitor(treeAdaptor);
		TreeVisitorAction actions = new TreeVisitorAction() {
			public Object pre(Object t) {
				System.out.println("App.main(...).new TreeVisitorAction() {...}.pre() " + t);
				return t;
			}

			public Object post(Object t) {
				System.out.println("App.main(...).new TreeVisitorAction() {...}.post() " + t);
				return t;
			}
		};
		v.visit(p.start().getTree(), actions);

	}
}
```