### The source code of this ICP is provided in this given link
Source Code: https://umkc.box.com/s/krfazbaxrjs08uqvh8gclejxgpauku22  
 
### Instructions to execute Source Code: LibraryManagementSystem 
* Step1: Start the Mongo Server 
* Step2: Install node modules (command: 'npm install') 
* Step3: Start node server (command: 'npm run start') 
* Step4: Navigate to localhost (http://localhost:3000/) to display and interact with the application 

In the above use case, implement update and delete functionality (user should able to update the book details and delete the book from the database)

### book-edit.component.html
```html
<!-- write code to edit and save book i this component -->

<div class="button-row">
  <a mat-raised-button color="warn" [routerLink]="['/books']">
    <mat-icon>list</mat-icon>
  </a>
</div>
<form [formGroup]="bookForm" (ngSubmit)="onFormSubmit(bookForm.value)">
  <mat-form-field class="example-full-width">
    <input matInput placeholder="ISBN" formControlName="isbn"
           [errorStateMatcher]="matcher">
    <mat-error>
      <span *ngIf="!bookForm.get('isbn').valid && bookForm.get('isbn').touched">Please enter ISBN</span>
    </mat-error>
  </mat-form-field>
  <mat-form-field class="example-full-width">
    <input matInput placeholder="Title" formControlName="title"
           [errorStateMatcher]="matcher">
    <mat-error>
      <span *ngIf="!bookForm.get('title').valid && bookForm.get('title').touched">Please enter Book Title</span>
    </mat-error>
  </mat-form-field>
  <mat-form-field class="example-full-width">
    <input matInput placeholder="Author" formControlName="author"
           [errorStateMatcher]="matcher">
    <mat-error>
      <span *ngIf="!bookForm.get('author').valid && bookForm.get('author').touched">Please enter Book Author</span>
    </mat-error>
  </mat-form-field>
  <mat-form-field class="example-full-width">
    <textarea matInput placeholder="Description" formControlName="description"
              [errorStateMatcher]="matcher"></textarea>
    <mat-error>
      <span *ngIf="!bookForm.get('description').valid && bookForm.get('description').touched">Please enter Book Description</span>
    </mat-error>
  </mat-form-field>
  <mat-form-field class="example-full-width">
    <input matInput placeholder="Publisher" formControlName="publisher"
           [errorStateMatcher]="matcher">
    <mat-error>
      <span *ngIf="!bookForm.get('publisher').valid && bookForm.get('publisher').touched">Please enter Publisher</span>
    </mat-error>
  </mat-form-field>
  <mat-form-field class="example-full-width">
    <input matInput placeholder="Published Year" formControlName="published_year"
           [errorStateMatcher]="matcher">
    <mat-error>
      <span *ngIf="!bookForm.get('published_year').valid && bookForm.get('published_year').touched">Please enter Published Year</span>
    </mat-error>
  </mat-form-field>
  <div class="button-row">
    <button type="submit" [disabled]="!bookForm.valid" mat-raised-button color="warn">
      <mat-icon>save</mat-icon>
    </button>
  </div>
</form>
```

```ts
import {Component, OnInit} from '@angular/core';
import {Router, ActivatedRoute} from '@angular/router';
import {ApiService} from '../api.service';
import {FormControl, FormGroupDirective, FormBuilder, FormGroup, NgForm, Validators} from '@angular/forms';

@Component({
  selector: 'app-book-edit',
  templateUrl: './book-edit.component.html',
  styleUrls: ['./book-edit.component.css']
})

export class BookEditComponent implements OnInit {
  bookForm: FormGroup;
  isbn: string = '';
  title: string = '';
  description: string = '';
  author: string = '';
  publisher: string = '';
  published_year: string = '';

  constructor(private router: Router, private route: ActivatedRoute, private api: ApiService, private formBuilder: FormBuilder) {

  }
  ngOnInit() {
    this.bookForm = this.formBuilder.group({
      'isbn': '',
      'title': '',
      'description': '',
      'author': '',
      'publisher': '',
      'published_year': ''
    });

    this.api.getBook(this.route.snapshot.params['id'])
      .subscribe(dt => {
        console.log(dt.isbn);
        this.bookForm = this.formBuilder.group({
          'isbn': dt.isbn,
          'title': dt.title,
          'description': dt.description,
          'author': dt.author,
          'publisher': dt.publisher,
          'published_year': dt.published_year
        });
      });
  }

  /*edit function*/

  onFormSubmit(form: NgForm) {
    this.api.updateBook(this.route.snapshot.params['id'], form)
      .subscribe(res => {
        let id = this.route.snapshot.params['id'];
        this.router.navigate(['/book-details', id]);
      }, (err) => {
        console.log(err);
      });
  }
}

```
### router-->book.js
```ts
var express = require('express');
var router = express.Router();
var Book = require('../models/Book.js');

/* GET ALL BOOKS */
router.get('/', function (req, res, next) {
  Book.find(function (err, products) {
    if (err) return next(err);
    res.json(products);
  });
});

/* GET SINGLE BOOK BY ID */
router.get('/:id', function (req, res, next) {
  Book.findById(req.params.id, function (err, post) {
    if (err) return next(err);
    res.json(post);
  });
});

/* SAVE BOOK */
router.post('/', function (req, res, next) {
  Book.create(req.body, function (err, post) {
    if (err) return next(err);
    res.json(post);
  });
});

/* UPDATE BOOK */

router.put('/:id', function (req, res, next) {
  var qry = {_id: req.params.id};
  var upd = { $set: req.body };
  Book.updateOne(qry, upd, function (err, post) {
    if (err)  {console.error(err);return next(err)}
    res.json(post);
  });
});

/* DELETE BOOK */

router.delete('/:id', function (req, res, next) {
  var qry = {_id: req.params.id};
  Book.deleteOne(qry, function (err, post) {
    if (err)  {console.error(err);return next(err)}
    res.json(post);
  });
});

module.exports = router;

```

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/ICP7/Documentation/screen/output1.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/ICP7/Documentation/screen/output2.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/ICP7/Documentation/screen/output3.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/ICP7/Documentation/screen/output4.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/ICP7/Documentation/screen/output5.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/ICP7/Documentation/screen/output6.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/ICP7/Documentation/screen/output7.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/ICP7/Documentation/screen/output8.JPG)
