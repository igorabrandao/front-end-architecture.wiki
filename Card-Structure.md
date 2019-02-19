# Card Structure & Options[](#menu-options)

### Card Structure


    <div class="card {{ fullCard }} {{ cardLoad }}" [@cardClose]="cardClose" [ngClass]="cardClass">
      <div class="card-header" *ngIf="title" demoRipple [ngClass]="headerClass">
        <h5>{{ title }}</h5>
        <span *ngIf="!classHeader">{{ headerContent }}</span>
        <span *ngIf="classHeader">
          <!--- card header html caption -->
        </span>
        <div class="card-header-right" *ngIf="!cardOptionBlock">
          <ul class="list-unstyled card-option" [@cardIconToggle]="cardIconToggle">
            <li *ngIf="!isCardToggled" (click)="toggleCardOption()"><i class="feather open-card-option icon-chevron-left"></i></li>
            <li><i class="feather {{ fullCardIcon }} full-card" (click)="fullScreen($event)"></i></li>
            <li><i class="feather minimize-card icon-minus" appCardToggleEvent (click)="toggleCard($event)"></i></li>
            <li><i class="feather icon-refresh-cw reload-card" (click)="cardRefresh($event)" ></i></li>
            <li><i class="feather icon-trash close-card" (click)="closeCard($event)"></i></li>
            <li *ngIf="isCardToggled" (click)="toggleCardOption()"><i class="feather open-card-option icon-x"></i></li>
          </ul>
        </div>
      </div>
    
      <div [@cardToggle]="cardToggle" class="card-block-hid">
        <div class="card-block" [ngClass]="blockClass">
          <!--- card content -->
        </div>
      </div>
    
      <div class="card-loader" *ngIf="loadCard"><i class="fa fa-spinner rotate-refresh"></i></div>
    </div>
    

### Card Options

**1) app-card**

tag for used function card at any where in theme directory with import **SharedModule**

**2) cardClass: string**

add custom class with **card**

**3) title: string**

set card title

**4) headerClass: string**

add custom class with **card-header**

**5) classHeader: boolean (default: false)**

if **true:** add **p tag** with class **code-header**

**6) cardOptionBlock: boolean (default: false)**

card options like: **toggle, full-screen card, minimize, refresh, close**

**7) blockClass**

add custom class with **card-block or card-body**