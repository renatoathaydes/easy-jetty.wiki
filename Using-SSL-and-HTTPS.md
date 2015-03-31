## Using SSL and HTTPS

You should avoid using HTTP (no encryption) in most cases. This page explains how to create a SSL certificate
that will allow you to serve traffic over HTTPS (encrypted), then shows how to use the certificate.

If you already have a certificate, skip the next section and just look at the code snippets in the following sections.

### Create a SSL Certificate

Enter the following command to generate a SSL Certificate:

```
keytool -genkeypair -keystore jettykeystore -alias jetty -genkey -keyalg RSA
```

You will be prompted to answer several questions, such as Organization Name, City etc. These will be included in the SSL Certificate your server will provide to clients.

One of the first questions, `What is your first and last name?`, is used to fill the `Common Name (CN)` of your certificate. You should answer with the hostname of your server, something like `mywebdomain.com`, for example.

> The first password you give is for the keystore as a whole. In Jetty, that's called the `keyStorePassword`.
> After the last question, you are asked to `Enter key password for <jetty>`. That's the `keyManagerPassword`.

### Let easy-jetty know about your SSL certificate

Example:

```java
easy.sslOnly(new SSLConfig("ssl/jettykeystore", KEYPASS, MANAGER_PASS))
    .resourcesLocation("public/")
    .start();
```

The above example supposes that you saved the keystore at `ssl/jettykeystore`. Replace `KEYPASS` and `MANAGER_PASS` with the `keyStorePassword` and `keyManagerPassword`, respectively (see previous section).

You do **not** need to worry about setting safe defaults, as EasyJetty will do that for you.

Here are the defaults used by EasyJetty (as recommended in [Jetty docs](http://www.eclipse.org/jetty/documentation/current/configuring-ssl.html)):

```java
setExcludeCipherSuites(".*NULL.*", ".*RC4.*", ".*MD5.*", ".*DES.*", ".*DSS.*")
setIncludeCipherSuites("TLS_DHE_RSA.*", "TLS_ECDHE.*")
setExcludeProtocols("SSLv3")
setRenegotiationAllowed(false)
```
