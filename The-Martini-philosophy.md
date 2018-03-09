Martini does things a little different to conventional static site generators. Martini does not directly provide a CLI to generate static websites. It, rather, provides you tools to compose a CLI that suit your needs.

Ideally, you static website using Martini would be composed of two parts:
+ Generator
+ Content

# Content
The site content is written in Markdown. The Generator reads the content and produces HTML pages from it. Static files like images, stylesheets, js files, etc are also stored along with the content.

# Generator

The Generator is a CLI written using Dart and `jaguar_martini` package. The Generator defines:
+ The HTML page generators for various sections, home page, etc
+ Defines shortcodes for usage in content

# Advantages of this approach

+ The site content is concise and does not contain:
    + HTML layout generators
    + Shortcode defenitions
+ Same Generator CLI can be used for multiple sites
+ Writing HTML generators and shortcodes in Dart provides much needed syntax highlighting, analyzer help and auto completion.