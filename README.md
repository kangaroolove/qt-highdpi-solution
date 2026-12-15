# Qt-HighDPI-Solution

This project shows how to solve high-DPI scaling problems in Qt applications.

The Qt documentation suggests enabling the `Qt::AA_EnableHighDpiScaling` attribute, but I found that it didn't work well, so I looked for alternatives. Two methods are described below.

## Before you start: OpenGL

Take extra care if your project uses OpenGL:

- If you write your OpenGL code directly in Qt, you probably don't need to do anything special.
- If you use a separate OpenGL library, such as one written by your colleagues, you may need to handle DPI yourself to get the correct window size and position.

Test your application to see whether it has these problems.

## Method 1: Upgrade Qt

1. Upgrade to Qt 6.3 or later.
2. Rebuild your project. No other changes are needed.

If you can't upgrade, or your project doesn't compile with Qt 6, use Method 2.

## Method 2: Set `QT_SCALE_FACTOR`

This method works with Qt 5 versions that support `QT_SCALE_FACTOR` (5.6 or later, if I remember correctly).

1. Calculate the scale factor of the screen.
2. Set the `QT_SCALE_FACTOR` environment variable before creating the `QApplication`:

```cpp
double scaleFactor = calculateScaleFactor();
qputenv("QT_SCALE_FACTOR", QByteArray::number(scaleFactor));

QApplication a(argc, argv);
```

The application then scales to the correct size, and its text stays sharp.

See [main.cpp](main.cpp) for the full code, including `calculateScaleFactor()`. It uses the Windows API, but the same idea applies on Linux and macOS: only the way you calculate the scale factor changes.

## Displaying sharp images and text

For the best results, use vector graphics such as SVG, together with `Qt::AA_UseHighDpiPixmaps` and `QIcon`. Based on the tests in this project, I recommend the following:

- **Style sheets:** use `image: url(...)`. `border-image` and `background-image` don't display correctly. See [mainwindow.cpp](mainwindow.cpp).
- **Fonts:** set font sizes in points throughout your application.
- **Pixmaps:** when you draw with `QPainter`, decorate buttons and so on, use a `QPixmap` produced by `QIcon`. See [customerwidget.cpp](customerwidget.cpp).

## Result

![Demo window comparing style sheet images, QPixmap and QIcon rendering, and a custom-painted widget](https://user-images.githubusercontent.com/16329871/170678289-9e9203e3-a5dc-4238-9f13-3969a4e0b122.png)
