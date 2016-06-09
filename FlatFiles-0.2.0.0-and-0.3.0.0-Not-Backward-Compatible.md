I have created a couple brand new releases of FlatFiles. They come packed with new features and performance enhancements. If you've been using FlatFiles for a while, you might notice this release is not backwards compatible.

## As of 0.2.0.0
I decided that Excel is not a true flat file and needing to support `OleDbConnection` (the underlying implementation) will make it harder to migrate FlatFiles to next generation platforms (.NET Core). If you were using these features, you can continue to reference the old NuGet package (0.1.17.0). Furthermore, I recommend you start looking at other options, such as EPPlus or ClosedXML for reading and writing Excel 2007+ workbooks. These projects are way more flexible.

The FlatFiles.Mvc project will no longer be maintained within the same solution. I pushed out a new release that only supports FlatFiles 0.1.14.0 up to 0.1.17.0. If you're using an older version of the FlatFiles.Mvc package, I'd recommend updating it *before* trying to upgrade FlatFiles. Going forward, I think it makes more sense the project be a separate GitHub project and it use a NuGet package reference to FlatFiles. This way they can be maintained separately.

FlatFiles no longer treats double and single quotes the same. Generally speaking, only double quotes should be used to support embedded commas and quotes in CSV files. That's why, going forward, only double quotes will be treated as quotes. I added the ability to specify a different quote character in `SeparatedValueOptions`, in case you need to support something different.

The new separated value parser should be significantly faster than before. I created a simple recursive descent parser to replace the `Regex` nastiness from before. Not only is it significantly faster, it supports more oddball CSV files. I also optimized the Type Mappers to read/write to object properties using run time-code generation, which is significantly faster than calling `PropertyInfo.GetValue` and `PropertyInfo.SetValue`. FlatFiles is now reading and writing 1,000,000 record CSV files in under 10 seconds.

## As of 0.3.0.0
