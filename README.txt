CSE MOTORS - HOME VIEW SUBMISSION FILES

INSTALL
Copy the contents of views/ and public/css/ into the same folders in your
existing project. Keep your existing server.js, layout, routes and public/images
folder. All styling is contained in public/css/styles.css; no home.css link
or additional stylesheet is needed.

The provided head partial keeps the original dynamic page title and includes
media="screen" and the viewport meta tag. Header and footer code are retained
from the existing project, including its dynamic copyright year. Navigation
retains the original labels with an accessible navigation landmark name.

The existing application layout should include <!DOCTYPE html>, <html lang="en">,
a #wrapper enclosing the header, navigation, main content and footer, and
a single <main> around the home view. The layout was not supplied.

IMAGE PATHS
Verify the filenames below against your public/images directory:
public/images/vehicles/delorean.jpg
public/images/upgrades/flux-cap.png
public/images/upgrades/flame.jpg
public/images/upgrades/bumper_sticker.jpg
public/images/upgrades/hub-cap.jpg
Do not add "public" to HTML image URLs. The Express static middleware serves
the public directory.

RESPONSIVE
Mobile styles are outside the sole media query. At 768px and wider, the
upgrades and reviews sit side by side inside a checkerboard frame; on mobile,
the reviews come first and upgrades remain two columns. Flex and grid items
can wrap or shrink. The hero's grid row grows with its content.

TESTING
- Run your existing project locally.
- Check the page with responsive browser tools at widths 320, 375, 768,
  1024 and 1440 pixels; test text zoom and keyboard focus.
- Run the WAVE extension on the fully rendered local page.
- Check the generated HTML and CSS against the W3C validators.
- Fix any remaining page-level errors before submitting.

The source was statically checked and foreground/background text contrast
was calculated. The actual images, layout, running server, WAVE extension,
and full rendered-page validator were not available in this workspace. A
zero-error WAVE result cannot be guaranteed until tested in your environment.

The provided navigation is still the original static list. Own Today is
disabled until the vehicle purchase/details route is supplied; upgrade links
open their corresponding images. Connect actual application routes when
they are available.
