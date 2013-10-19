RMStore delegates transaction persistence and provides two optional reference implementations for storing transactions in the Keychain or in `NSUserDefaults`. You can implement your transaction, use the reference implementations provided by the library or, in the case of non-consumables and auto-renewable subscriptions, get the transactions directly from the receipt.

#Reference implementations

##RMStoreKeychainPersistence

`RMStoreKeychainPersistence` is the reference implementation for persisting transactions in the Keychain. Given that the Keychain is not intended for storing complex structures, `RMStoreKeychainPersistence` only persists product identifiers and their stock.

###Setup

To use `RMStoreKeychainPersistence` add the following files to your project from [RMStore/Optional](https://github.com/robotmedia/RMStore/tree/master/RMStore/Optional):

* [RMStoreKeychainPersistence.h](https://github.com/robotmedia/RMStore/blob/master/RMStore/Optional/RMStoreKeychainPersistence.h)
* [RMStoreKeychainPersistence.m]((https://github.com/robotmedia/RMStore/blob/master/RMStore/Optional/RMStoreKeychainPersistence.m)

You will also need to link against `Security.framework`.

##RMStoreUserDefaultsPersistence

###Setup

To use `RMStoreUserDefaultsPersistence` add the following files to your project from [RMStore/Optional](https://github.com/robotmedia/RMStore/tree/master/RMStore/Optional):

* [RMStoreTransaction.h](https://github.com/robotmedia/RMStore/blob/master/RMStore/Optional/RMStoreTransaction.h)
* [RMStoreTransaction.m]((https://github.com/robotmedia/RMStore/blob/master/RMStore/Optional/RMStoreTransaction.m)
* [RMStoreUserDefaultsPersistence.h](https://github.com/robotmedia/RMStore/blob/master/RMStore/Optional/RMStoreUserDefaultsPersistence.h)
* [RMStoreUserDefaultsPersistence.m]((https://github.com/robotmedia/RMStore/blob/master/RMStore/Optional/RMStoreUserDefaultsPersistence.m)

###Obfuscation

By default `RMStoreUserDefaultsPersistence` stores transactions in `NSUserDefaults` as objects using `NSCoding`, as a form of weak obfuscation. For better security, you might want to provide your custom obfuscation. You can do this by subclassing `RMStoreUserDefaultsPersistence` and overriding the methods defined in the `Obfuscation` category.

```objective-c
- (NSData*)dataWithTransaction:(RMStoreTransaction*)transaction;

- (RMStoreTransaction*)transactionWithData:(NSData*)data;
```

You will be obfuscating `RMStoreTransaction` instances, an analogue of `SKPaymentTransaction` which supports `NSCopying`, unlike the original. This should make your work a little simpler.

#Custom persistence


#Setting the persistor

No matter if you use a custom or reference persistor, you will need to set it at startup. For example:

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    _persistor = [[RMStoreKeychainPersistence alloc] init];
    [RMStore defaultStore].transactionPersistor = _persistor;
    // Your code
    return YES;
}
```

Bear in mind that `transactionPersistor` is a weak property. In the above example the app delegate is responsible of retaining the persistor.

#Using the receipt

