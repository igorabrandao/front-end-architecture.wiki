# Menu Options[](#customization)

#### Menu Interfaces

    export interface Menu {
        label: string;
        main: MainMenuItems[];
    }
    
    export interface MainMenuItems {
        state: string;
        short_label?: string;
        main_state?: string;
        target?: boolean;
        name: string;
        type: string;
        icon: string;
        badge?: BadgeItem[];
        children?: ChildrenItems[];
    }
    
    export interface ChildrenItems {
        state: string;
        target?: boolean;
        name: string;
        type?: string;
        children?: ChildrenItems[];
    }
    
    export interface BadgeItem {
        type: string;
        value: string;
    }
    

#### Menu Parameters

**1) label**

set title for groups of **routerLink** like, Navigation, UI Element, Forms, etc.

**2) main**

use array of **MainMenuItems** interface

**3) state**

the route to put in **routerLink**

**4) short\_label**

used first letter of **name** inside icons

**5) main\_state**

if you wat used sub module **routerLink** as main link at that time use **root state** in main\_state

**6) target**

if you want to open next page in new tab then set to **true**, false(default)

**7) name**

The **title** shown in the navigation menu

**8) type**

used like, **link, sub, external**

**9) external**

used for set external link in menu

**10) icon**

the **feather** icon to be used

**11) badge**

Text that you want to display on **badge.value** can be **title** of badge and **badge.type** used like **primary, danger, warning, success, info**

**12) children**

used interface **ChildrenItems** for level menu.