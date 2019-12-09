### Component Organization
* Root
   * App
      * NavBar - (Header)
      * MainContent
      * Footer
### Rendered within MainContent
* `/`
   * Application Information Page
* `/login`
   * SessionForm
* `/signup`
   * SessionForm
* `/home`
   * Home
* `/users/:username`
   * Profile
      * AboutMe
      * Hobbies
      * Reviews
      * Things
* `/browse`
   * Things
   * Sidebar
* `/things/:product_id`
   * ProductDetails
      * Reviews
      * ReviewForm
