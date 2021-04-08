# Questions

* If someone belongs to the School of Medicine, they have the choice between SOM and university logo. Which should be selected by default? Currently, the university logo is selected by default.
* If someone belongs to Peabody, should they be given the option to choose from all the Peabody logos? Same question for Libraries.
  * Available Peabody logos: institute, conservatory, preparatory
  * Available Library logos: libraries, sheridan libraries, sheridan museums
* Need the following optional logo files: SafeZone, JHU Social Compact

# Known issues with how the signature displays in certain conditions

## Dark mode

### Color choice
Email clients automatically change the color of text to work on a dark background. There is no way to specify to an email client which color should be used in light vs. dark mode.

### Logo clear space
Usually, we do not include any clear space in a logo image file, but this led to a sloppy display in dark mode. Example display of the Facebook logo in dark mode:

![Screen Shot 2021-04-08 at 3 59 20 PM](https://user-images.githubusercontent.com/1202305/114088831-6fdfae80-9883-11eb-99be-ebc0dfee8837.png)

To combat this display in dark mode, a small amount of padding was added around the social media and JHU logos for nicer display in dark mode:

![Screen_Shot_2021-04-08_at_12 40 00_PM](https://user-images.githubusercontent.com/1202305/114088085-a5d06300-9882-11eb-9279-f08e6e295190.png)

Note: Since the JHU logo is larger, it needed about double the extra padding as the social media icons. For this reason, in dark mode, the edges of the images do not perfectly align, but the edges of the actual logos do align. This will only be noticed in dark mode. If this is a major issue, it can be fixed by giving the social media icons and the JHU logo equal padding (it looks a little weird).

## Mac Mail

The size of the JHU logo is actually 3x the size it appears in the email signature so that the logo looks crisp on screens with higher pixel density. In Mac Mail, the side effect of this is that the email window needs to be at least the width of the original image; otherwise, the logo pops out of its layout.

![Screen_Shot_2021-04-08_at_12 56 39_PM](https://user-images.githubusercontent.com/1202305/114088065-a0731880-9882-11eb-94e4-5704bd199a60.png)

## User editing

If a user decides to edit the email signature, this will likely mess up the code that was used to position the elements.

