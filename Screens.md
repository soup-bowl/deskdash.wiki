Screens are dynamically loaded from the **[segments directory](https://github.com/soup-bowl/deskdash/tree/main/segments)** local to the application. The structure for detection must be a unique directory name with no symbols or spaces, and a HTML and JS file each with the folder name. The JavaScript function called each second is `update_{directoryname}`.

The following are examples of what each default screen setting can do.

# timedate
![](https://www.soupbowl.io/wp-content/uploads/2021/05/Screenshot_20210520_205713.png)

Simply shows the current time and date.

# communicator
![](https://www.soupbowl.io/wp-content/uploads/2021/05/Screenshot_20210520_205742.png)

Shows computer information made available by the [Communicator API][api].

# netscan
![](https://www.soupbowl.io/wp-content/uploads/2021/05/Screenshot_20210520_205843.png)

Shows network scan information made available by the [Communicator API][api].

# crypto
![](https://www.soupbowl.io/wp-content/uploads/2021/05/Screenshot_20210520_205833.png)

Shows defined crypto graphs from [CoinGecko](https://www.coingecko.com/en).

[api]: https://github.com/soup-bowl/deskdash-communicator

_Screenshots taken on KDE running Reactionary theme (Windows 9x application style & Windows Classic colour scheme)._