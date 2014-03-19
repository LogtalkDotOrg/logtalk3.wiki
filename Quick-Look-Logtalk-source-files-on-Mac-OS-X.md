Mac OS X supports previewing files without opening them using a feature named QuickLook. By default, quick looking a file is just a question of selecting it in the Finder and pressing the keyboard's space bar. To make this feature also work for previewing Logtalk source files, you can add the necessary registry information to a text editor such as TextMate 2 by editing the application `Info.plist` file and adding the following lines to the `UTImportedTypeDeclarations` section:

		{
			UTTypeIdentifier   = "org.logtalk";
			UTTypeTagSpecification = {
				public.filename-extension = ( lgt, logtalk );
			};
			UTTypeConformsTo   = ( "public.source-code" );
			UTTypeIconFile     = "Logtalk";
			UTTypeDescription  = "Logtalk source";
			UTTypeReferenceURL = "http://logtalk.org";
		},

After saving the `Info.plist` file, close TextMate if open and re-open it. Then try to a QuickLook a Logtalk source file. You should get a preview window with nice syntax highlighting for your code.