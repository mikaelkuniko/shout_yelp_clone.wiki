# Wireframe
## Home Page
* Header (flex-direction: column)

  * Nav-bar (flex-direction: column)
    * Upper-Nav (flex-direction: row)
      * Upper-left-home
        * home button
      * search-bar-form-container
        * search-bar-form (flex-direction: row)
      * upper-right-buttons (flex-direction: row)
        * nav-buttons-container (flex-direction: row)
          * for-business        
          * write-review
          * login
          * sign-up

    * Lower-Nav (flex-direction row)
      * restaurant-dropdown (flex-direction: row, flex-wrap: wrap)
      * Home-services-dropdown (flex-direction: row, flex-wrap: wrap)
      * Auto-services-dropdown (flex-direction: row, flex-wrap: wrap)
      * More-restaurant-dropdown (flex-direction: row, flex-wrap: wrap)

  * rotating-services-container (flex-direction: row)
    * loading-bars (flex-direction: column)
    * service-container (flex-direction: column)
      * service-title
      * service-button

* Body (flex-direction: column)

  * recent-activities (flex-direction: column, bottom-border: solid .5px grey)
    * recent-activities-header
    * recent-activities-card-container (flex-direction: row, flex-wrap: wrap, justify-content: space-between)
      * recent-activities-card (flex-direction: column, margin: 32px, 0px, 0px,0px)
        * activity-header (flex-direction: row)
          * user-image
          * activity-header-right-container (flex-direction: column)
            * User-name
            * activity 
        * activity-image
        * activity-review-container (flex-direction: column)
          * business-name
          * review-stars (optional)
          * review (optional)
          * continue-reading-link
    * show-more-activities button

  * categories-container (flex-direction: column)
    * categories-header
    * categories-cards-container (flex-direction: row, flex-wrap: wrap, justify-content: space-between)
      * category-card (flex-direction: column)
        * category-icon
        * category-name

* footer
  * using Marc's footer

## Business Page
* header (width: 100%, margin: 0)
  * Nav-bar
   * using the previously constructed nav bar
  * photo-header (width: 100%, margin: 0, padding: 0, position: relative)
    * photo-content-container(position: absolute)
      * photo-content
        * photo-header-content (flex-direction: column)
          * business-name
          * business-review-container (flex-direction: row)
            * stars-container
              * stars
            * reviews
          * upper-header-details (flex-direction: row)
            * claimed 
            * expense
            * business-type
            * edit-button
          * lower-header-details (flex-direction: row)
            * hours-div
            * see-hours-detail-div
        * see-all-photos
    * photo-carousel (flex-direction: row, width 100%, padding: 0, margin:0, position: relative)
      * photo1-div (margin: 0, padding: 0)
      * photo2-div (margin: 0, padding: 0)
      * photo3-div (margin: 0, padding: 0)
      * photo4-div (margin: 0, padding: 0) 
    * left-nav-icon (position: absolute)
    * right-nav-icon (position: absolute)
* body
  * body-main (flex-direction:)
    * business-user-crud

    * menu-container
    * location-hours-container
    * amenities-container
    * reviews
  * sticky-side-bar (position: sticky)

  



    






 


