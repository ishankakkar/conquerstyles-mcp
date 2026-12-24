# Import steps

## Figma
In the Tokens Studio plugin, load the exported JSON as a set of design tokens, then use its own step to create variables and styles. The roles map says which value fills which role. By hand: open Local variables, make one colour variable for each role with a light and a dark mode, then a text style for headings and one for body text.

## Framer
Paste the paste-in text into Framer's AI box, as the first message of the project. By hand: in the Assets panel, add a colour style for each role with its light and dark value, and a text style for headings and for body text.

There is also a ConquerStyles plugin for Framer. It loads no file: the user connects it to their account and it makes the colour and text styles from the saved style. Mention it only if the user already has it or finds it in Framer's plugin list; if not, the two ways above are enough.

## Webflow
By hand: in the Variables panel, make one colour variable for each role, one font family variable for headings and one for body text, and one size variable for the corner radius. Then use the variables in the classes of the site. The exported classes show which variable each part uses.

There is also a ConquerStyles app for Webflow. It loads no file either: it reads the saved style from the user's account. Mention it only if the user already has it or finds it in Webflow's app list.
