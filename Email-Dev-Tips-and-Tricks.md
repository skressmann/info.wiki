# Useful Email Development Links
* https://www.campaignmonitor.com/css/
* https://caniuse.email/
* https://litmus.com/lp/state-of-email-2017
* https://www.smashingmagazine.com/2017/01/introduction-building-sending-html-email-for-web-developers/
* https://www.campaignmonitor.com/dev-resources/guides/mobile/
* http://foundation.zurb.com/emails.html


# Analytics & Metrics
* 20% is a good open rate,
* 3 to 7% is a good clickthrough rate,
* 5% is a poor bounce rate,
* 0.01% is a poor spam rate,
* 1% is a poor unsubscribe rate.

# General
- Whenever there is a two-column section, the columns need to be equal width. This will ensure predictable and uniform outcome across all email clients.

Below are tips and workarounds for issues encountered in specific email clients

# Outlook
### Fonts Reverting to Times New Roman
Workaround in the following blog half way down: https://www.campaignmonitor.com/blog/email-marketing/2019/02/10-things-need-know-web-fonts-email-right-now/

### Images vertically stretching
Older outlooks will stretch images vertically that don’t have width/height values. Place both max-width and max-height values in pixels on the < img> tag. 

### Line-height issues
When testing for Outlook Web services, the line-height property is often ignored, the result being inaccurate spaces between lines of text – usually higher than intended. There are two fixes:
Place the following style tag up the top of the html page but outside the < head> < /head >:
```
< head>
.
.
.
< /head>

< style> 
.ExternalClass * { line-height: 100% }   
< /style> 
```
Hotmail places everything in a class called ExternalClass. Outlook web services also obey this rule. By including the above style tag it resets all line-height within the document and allows correct rendering of intended spacing rules. 

– In case if above does not work then add “ mso-line-height-rule:exactly; ” right before the line-height declaration. For example:     <td style= ”mso-line-height-rule: exactly; line-height: 50px;” >

### Text underlining issue
Outlook often treats email addresses, phone numbers and url’s as though they should be active links: underlines and turns them blue. It will often even ignore inline styling of text-decoration:none. The fix is to place a global rule in < style>< /style>: a { text-decoration: none; }<br>
Also note for testing emails on Outlook.com or Outlook365 there should be no blank links, ie if there is a href="#" or href="" anywhere in the email then every link will show up underlined.

### Buttons with Borders AND Rounded Corners
Use the following code to create html buttons that will work across all ESP’s. Use padding on <td> to
be able to control spacing around the text without having to use any empty cells: 
```
< table  border="0" cellpadding="0" cellspacing="0" align="center" style="-webkit-border-radius:3px; -moz-border-radius:3px; border-radius:3px; background-color:#e57121; border-left:2px solid #ffffff; border:2px solid #ffffff; display:inline-block !important;" >   
< tr >     
< td style="background-color:#e57121; padding:5px 30px; font-family: Helvetica, Arial, sans-serif; font-size:18px; font-weight:bold; text-decoration:none;" color="#ffffff">< a href=" " style=" color:#ffffff; text-decoration:none; " target="_blank">Try Unlimited Digital Access< /a>< /td >< /tr > < /table >
```
### Large vertical gaps in Outlook 2013
In newer Outlooks, 2013 and above, cells that have an image with a height of 20 px or less will show gaps around the image. The fix is to place style="font-size : 0;" on the enclosing td cell.

### Borders on Tables
If borders are acting strage – sitting on the outer edge or extra gaps, then place the following css on the table tag that has the border attribute:       Border-collapse: collapse;
<br><br>

# Outlook 365 and Outlook.com
### Borders around images
If thin borders appear around images then place font-size:0 on the td tag. This will also take care of the similar issue happening in Outlook 2013<br>

### Links getting underlined
outlook webmail does not like blank links such as href = "" or href="#".
<br><br>

# Hiding/Showing - Swapping Content for Mobile
Outlook and Yahoo do not obey display:none in a simple way. Please refer to the code for the first rows in http://la.tribpubads.com/email-foodbowl-cocktail/index.html and
http://la.tribpubads.com/email-foodbowl-attica/index.html
important: must include <br>
`<style>
.swapper1 { 
display: none; 
max-height: 0px; 
overflow: hidden;
visibility: hidden; 
} 
</style>` <br>
somewhere above the content, and must wrap the hiding parts with `<!--[if !mso 9]><!--> <!--<![endif]-->` for Outlook but at the same time can not have any other outlook conditionals within that block of code


# iOS
### Dates and street addresses underlined and linked
First place the following style in the head section
```
< style type="text/css" media="screen"> 
    .iosFix a { text-decoration:none; color:#212121; pointer-events: none; } 
< /style> 
```
Then wrap the dates or street addresses that are hyperlinked with 
< a href="" class=”iosFix” style=”text-decoration:none; color:#000000; pointer-events:none;”> date/address< /a>
It is important to remember to change the text color to match the rest of surrounding copy, also the href value should be left blank and not #, this way if the user accidentally clicks the numbers the page will not reload.<br>

### iPhone X Bottom cut off
Place a class name such as footr on the outer td of footer, then place the following media query which targets iPhone X only in styles<br>
@media only screen and (device-width : 375px) and (device-height : 812px) and (-webkit-device-pixel-ratio : 3) { 
  .footr {padding-bottom: 20px !important;} 
}

### iPad Pro 12.5 and 10.9 Media Queries
The following media queries target the two iPad pro tablets. Place the code included for stacking responsive two-columns<br>

  @media only screen
  and (min-device-width: 1024px)
  and (max-device-width: 1366px)
  and (-webkit-min-device-pixel-ratio: 2) {
  .emailContainer{width:700px !important;}
  .flexibleColumn{width:50% !important;}
  }

  @media only screen
  and (min-device-width: 834px)
  and (max-device-width: 1112px)
  and (-webkit-min-device-pixel-ratio: 2) {
  .emailContainer{width:700px !important;}
  .flexibleColumn{width:50% !important;}
  }
<br><br>

# Gmail
Gmail places a dashed border under dates/numbers/addresses<br>
The fix is to wrap them with the same iOS fix from above
<br>

# Gmail App for iOS and Gmail App for Android
The body of email gets shifted to the left, showing a large white margin on the right. The fix is to place a class on the < table> immediately after < body> that wraps the entire email, then call this class in the style tag in the 480px media query with the following: .className { width:100vw !important; }

# Android 4.4 Left Margin
The body of email gets shifted to the right, showing a large white margin on the left. The fix is to place <br>
`body, #bodyTable, #bodyCell{height:100% !important; margin:0 !important; padding:0; width:100% !important;} <br>
div[style*="margin: 16px 0;"] { margin: 0 !important; }`
in the styles file

# Buttons on Firefox
Buttons with borders look off on Firefox desktop
Firefox places borders on the inside, as opposed to webkit which places it on the outside. To counter this, place `box-sizing:border-box` on the table element that has the border property.


# Yahoo Mail
### Tables not centering
Even with align=”center”  table elements might be left aligned. The fix is to wrap the table in another table with width=”100%”, then on the inner table place the right width and again align=”center”

### Button height collapsing
Place height value on < td > or on < table > but as height =”60”  as opposed to style =”height:60px;”

### Display:none does not work
Yahoo Mail strips display: none from inline styles and the head tag. Strangely it will leave alone a style block within the body. To show/hide code for mobile that will work in Yahoo apply a class to the hiding section (eg codeHider) then in the body add a style block<br>
< style>.codeHider {max-height: 0px; overflow: hidden; display: none} </style> 

### Images not Loading
Check to see if there is a space in the src attribute between the quotation marks
<br><br>

# General CSS Trickery
### Superscripts 
Use the following css for making superscripts such as  ® ™ © to work with Outlook and others:
< sup style="position:relative; font-size:11px; margin-left:0.15em; line-height:0.5em">&reg;< /sup>

### Floated Child Elements – Collapsed Height
Lets say you have two div containers floated left intended to sit next to each other. The float property will cause the parent container’s height to collapse. The fix is to place the following css on the parent div:
Overflow: auto;
Width: 100%;

## Responsive: Gaps Between Tables in Gmail App
Place a css style of    border-space:0;  on both of the two tables that have a space between them in Gmail for iOS 

<br><br>

## Responsive iframes
Place the following css within your style tag or on the iframe tag itself (inline):
allowfullscreen="true"; 
allowtransparency="true";
box-sizing: border-box; 
transform-origin: center top; 
backface-visibility: hidden; 
width:100%;

<br><br>

## Responsive Horizontal Divider Lines
The following creates a thin gray divider line on a white background with 20px padding on each side, responsive, and it seems to work in Outlook and other email clients. To make the divider line thicker just increase the height on hr:
< td width="100%" height="5" valign="middle" align="left" bgcolor="#ffffff" style="padding:20px 20px 10px; line-height:5px;">
< hr style="height:1px; background-color:#CCCCCC; border:0;" />< /td>