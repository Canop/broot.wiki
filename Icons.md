First commit here: https://github.com/Canop/broot/pull/299

Some guidelines on setting up an already existing font: https://github.com/Canop/broot/issues/333#issuecomment-794885569

To create a new font, I use fontforge's python API. 

This is the code I used to import svg's from vscode and combine everything into a single ttf
(as is, depends on my system but should give enough hints): 

```

import sys
sys.path.insert( 0, '/nix/store/0zn6k9k6abkr88dw0z5pwi1hbrgc82sv-fontforge-20200314/lib/python3.8/site-packages' )
import fontforge
font = fontforge.font()
icon_dir='/home/zx/.tmp/vscode-icons/icons/'
mappings = open( "icon_mappings", "r" ).read().split( '\n' )
mappings_pair = [ y.split( ' ' )   for y in  mappings[:-1] ]


# Run in chunks
for ( file, point ) in mappings_pair:
    if file[0] != '#':
        unicode_point = int( point, 16 )  
        print( "embedding " + file + " at " + point ) 
        glyph = font.createChar (unicode_point)
        glyph.importOutlines( icon_dir + file )

font.encoding="UnicodeFull"
font.generate( "blah.ttf" )


``` 

