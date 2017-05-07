This is a rough sketch of the proposed database schema, which will take advantage of SqlAlchemy enabling column entries to be strings of arbitrary length. This means the equipment columns can be simplified via the usage of stringified JSON in some columns of the character table. Which is a bit crude, and intersectional tables could be created instead, if we decide to do so.

![Database Schema](https://github.com/couger01/CS-330-Final-Project/blob/master/dev_images/IMG_20170507_163954.jpg)
