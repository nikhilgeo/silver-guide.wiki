## adb commands
* adb shell pm list packages -f

## apktool - extract,decode the apk
* apktool d app.apk - decode-extract
* apktool b foldername -o new.pak - build apk from decoded folder (sign the apk afterwards)

## SignApk - Sign apk after edit
* https://github.com/techexpertize/SignApk
* java -jar signapk.jar certificate.pem key.pk8 your-app.apk your-app-signed.apk

## frida
1. Manipulate the function parameter values
* When there is no function overloading
	1. Int - Make a new implementation of the function by class_wraper.function.implementation. Then call the actual implementation by passing what ever int value u want.
	2. String - Non-primitive datatype, so step 1- create a string by instantiating String class object. Step 2- Make a new implementation of the function by class_wraper.function.implementation. Then call the actual implementation by passing what ever int value u want.
* When there is function overloading
	1. Overload by class_wraper.fun.overload('arg_type1','arg_type2',..).implementation = fun (a,b,..)
	2. To overload the constructor make use of $init instead of function name i.e the class name of the constructor.
        3. String - java.lang.String, Byte - [B, Int - Int
2. Call a class method
	1. Find a loaded instance of the class by Java.choose() and class the needed function