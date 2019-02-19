# HTML Structure[](#card-structure)

### Header Structure

    <div class="pcoded-container navbar-wrapper">
        <nav class="navbar header-navbar pcoded-header"  [attr.header-theme]="headerTheme" [attr.pcoded-header-position]="pcodedHeaderPosition">
            <div class="navbar-wrapper">
                <div class="navbar-logo">
                    <!--- nav-bar content -->
                </div>
                <div class="navbar-container container-fluid">
                    <ul class="nav-left">
                        <!--- nav-bar left content -->
                    </ul>
                    <ul class="nav-right">
                        <!--- nav-bar right content -->
                    </ul>
                </div>
            </div>
        </nav>
    </div>
    

### Sidebar/Menu Structure


    <nav id="main_navbar" class="pcoded-navbar">
        <div class="pcoded-inner-navbar main-menu" appAccordion>
            <div class="">
                <div class="main-menu-header">
                    <!--- menu main header -->
                </div>
                <div class="main-menu-content">
                    <!--- menu main content -->
                </div>
            </div>
            <div class="d-color">
                <div class="pcoded-navigation-label" [attr.menu-title-theme]="menuTitleTheme">Navigation</div>
                <ul class="pcoded-item pcoded-left-item">
                    <li>
                        <a [routerLinkActive]="['active']" [routerLink]="['/', 'home', 'default']" class="ripple" appAccordionToggle>
                            <span class="pcoded-micon"><i class="feather icon-home"></i><b>Home</b></span>
                            <span class="pcoded-mtext">Home</span>
                            <span class="pcoded-badge label label-success">New</span>
                            <span class="pcoded-mcaret"></span>
                        </a>
                    </li>
                    <li [routerLinkActive]="['active']" class="pcoded-hasmenu">
                        <a [routerLinkActive]="['active']" href="javascript:;" class="ripple" appAccordionToggle>
                            <span class="pcoded-micon"><i class="feather icon-users"></i><b>Widget</b></span>
                            <span class="pcoded-mtext">Widget</span>
                            <span class="pcoded-badge label label-success">Latest</span>
                            <span class="pcoded-mcaret"></span>
                        </a>
                        <ul class="pcoded-submenu">
                            <li>
                                <a [routerLinkActive]="['active']" [routerLink]="['/', 'home', 'default']" class="ripple" appAccordionToggle>
                                    <span class="pcoded-micon"><i class="feather icon-globe"></i><b>Default</b></span>
                                    <span class="pcoded-mtext">Default</span>
                                    <span class="pcoded-badge label label-success">5+</span>
                                    <span class="pcoded-mcaret"></span>
                                </a>
                            </li>
                        </ul>
                    </li>
                </ul>
            </div>
        </div>
    </nav>
    

### Main Structure


    <div id="pcoded" class="pcoded">
        <div class="pcoded-overlay-box"></div>
        <div class="pcoded-container navbar-wrapper">
            <nav class="navbar header-navbar pcoded-header">
                <!--- header structure -->
            </nav>
            <div id="sidebar" class="users p-chat-user showChat">
                <!--- chat user list -->
            </div>
            <div class="showChat_inner">
                <!--- chat messages -->
            </div>
            <div class="pcoded-main-container" [style.margin-top]="headerFixedMargin">
                <div class="pcoded-wrapper">
                    <nav id="main_navbar" class="pcoded-navbar">
                        <!--- sidebar/menu structure -->
                    </nav>
                    <div class="pcoded-content">
                        <app-breadcrumbs></app-breadcrumbs>
                        <div class="pcoded-inner-content">
                            <div class="main-body">
                                <div class="page-wrapper">
                                    <app-spinner></app-spinner>
                                    <!--- page main body -->
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>