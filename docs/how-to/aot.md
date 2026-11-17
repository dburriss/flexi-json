# Publish an app that uses Flexi.Json with Native AOT

`Flexi.Json` itself is AOT safe (no reflection, no `printf`, no regex), but publishing an app with Native AOT reports
two warnings about `FSharp.Core`: IL3053 and IL2104. They come from its printf and reflection code, which this library
does not call (see [dotnet/fsharp#17324](https://github.com/dotnet/fsharp/issues/17324)). Nothing is reported for
`Flexi.Json`.

1. Publish as usual:

   ```sh
   dotnet publish -c Release -r <rid>
   ```

2. To silence the two upstream warnings, add this to your project file:

   ```xml
   <NoWarn>IL2104;IL3053</NoWarn>
   ```
