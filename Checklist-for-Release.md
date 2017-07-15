# Checklist for Release

## default configuration

1. Open Option dialog
1. Press 'Set Default'
1. Press OK

### when there is no selection

1. not select anything on the code editor
1. right-click on the code editor
1. expect: the menu item is not displayed

### when there is a selection

1. select some code on the code editor
1. right-click on the code editor
1. expect: the menu item is displayed

### copying text

1. select some code on the code editor
1. right-click on the code editor
1. select 'Copy With Line Numbers'
1. expect the selected text with line numbers is sent to clipboard

## customized configuration

set the following template to Option dialog

    {FullPath}({TopLineNumber}) - ({BottomLineNumber}):
    {Selection}

    {SelectionNoTab}


### when there is no selection

1. not select anything on the code editor
1. right-click on the code editor
1. expect: the menu item is displayed

### when there is a selection

1. select some code on the code editor
1. right-click on the code editor
1. expect: the menu item is displayed

### copying text

1. select some code on the code editor
1. right-click on the code editor
1. select 'Copy With Line Numbers'
1. expect the selected text with line numbers is sent to clipboard. the text's tabs are replaced to spaces.

