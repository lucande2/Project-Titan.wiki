## Users Table
```
`create table users
(
    id                   int auto_increment
        primary key,
    username             varchar(50)                                                                                                           not null,
    email                varchar(255)                                                                                                          not null,
    password             varchar(255)                                                                                                          not null,
    created_at           timestamp                                                                                   default CURRENT_TIMESTAMP null,
    role                 varchar(255)                                                                                default 'user'            not null,
    health_focus         enum ('healthy', 'weight_loss', 'athlete')                                                  default 'healthy'         not null,
    dietary_restrictions enum ('Unrestricted', 'Vegetarian', 'Vegan', 'Nut Allergy', 'Lactose Intolerance', 'Other') default 'Unrestricted'    not null,
    biological_sex       enum ('male', 'female')                                                                                               not null,
    profile_privacy      tinyint(1)                                                                                  default 1                 null,
    site_theme           varchar(255)                                                                                default 'blueberry'       null,
    constraint email
        unique (email),
    constraint username
        unique (username)
);`
```
The "users" table is designed to store information about users in a system. Each user is assigned a unique identifier ("id") that automatically increments for new entries. The table includes columns for the user's username, email, and password, all of which are required fields. The "created_at" column is a timestamp that records the date and time when the user's entry is created, with a default value set to the current timestamp. The "role" column determines the user's role and is set to 'user' by default. The "health_focus" column specifies the user's health goal, with options including 'healthy', 'weight_loss', or 'athlete', defaulting to 'healthy'. The "dietary_restrictions" column indicates any dietary restrictions the user may have, such as 'Vegetarian', 'Vegan', 'Nut Allergy', 'Lactose Intolerance', or 'Other', with 'Unrestricted' as the default value. The user's biological sex is recorded in the "biological_sex" column, which can have values of 'male' or 'female'. The "profile_privacy" column is a boolean value that determines whether the user's profile is private or public, with a default value of 1 (private) and the option to be null. Lastly, the "site_theme" column allows customization of the user's site theme, with a default value of 'blueberry' and the option to be null. Unique constraints are applied to the "email" and "username" columns to ensure their values are unique across the table, preventing duplication of user accounts.


## Food Tables
```
create table food
(
    id                  int auto_increment
        primary key,
    name                varchar(100)                                                         null,
    brand               varchar(100)                                                         null,
    food_group          enum ('Grains', 'Fruits', 'Vegetables', 'Proteins', 'Dairy', 'Oils') null,
    serving_size        int                                                                  null,
    serving_measurement enum ('Grams', 'Cups', 'Ounces', 'Pieces')                           null,
    created_at          timestamp default CURRENT_TIMESTAMP                                  null,
    calories            int                                                                  null
);

create table additional_info
(
    food_id        int not null
        primary key,
    cholesterol    int null,
    dietary_fibres int null,
    total_sugars   int null,
    proteins       int null,
    sodium         int null,
    constraint additional_info_ibfk_1
        foreign key (food_id) references food (id)
);

create table fats
(
    food_id        int not null
        primary key,
    total          int null,
    saturated_fats int null,
    trans_fats     int null,
    constraint fats_ibfk_1
        foreign key (food_id) references food (id)
);

create table ingredients
(
    id   int auto_increment
        primary key,
    name varchar(100) null
);

create table food_ingredients
(
    food_id       int null,
    ingredient_id int null,
    constraint food_ingredients_ibfk_1
        foreign key (food_id) references food (id),
    constraint food_ingredients_ibfk_2
        foreign key (ingredient_id) references ingredients (id)
);

create index food_id
    on food_ingredients (food_id);

create index ingredient_id
    on food_ingredients (ingredient_id);

create table nutrients
(
    id          int auto_increment
        primary key,
    name        enum ('Vitamin D', 'Vitamin C', 'Vitamin A', 'Vitamin E', 'Vitamin K', 'Vitamin B1', 'Vitamin B2', 'Vitamin B3', 'Vitamin B5', 'Vitamin B6', 'Vitamin B7', 'Vitamin B9', 'Vitamin B12', 'Calcium', 'Iron', 'Magnesium', 'Phosphorus', 'Potassium', 'Zinc', 'Chloride', 'Chromium', 'Copper', 'Fluoride', 'Iodine', 'Manganese', 'Molybdenum', 'Selenium', 'Sulfur') null,
    amount      int                                                                                                                                                                                                                                                                                                                                                                 null,
    measurement enum ('mcg', 'mg')                                                                                                                                                                                                                                                                                                                                                  null
);

create table food_nutrients
(
    food_id     int null,
    nutrient_id int null,
    constraint food_nutrients_ibfk_1
        foreign key (food_id) references food (id),
    constraint food_nutrients_ibfk_2
        foreign key (nutrient_id) references nutrients (id)
);

create index food_id
    on food_nutrients (food_id);

create index nutrient_id
    on food_nutrients (nutrient_id);

create table tags
(
    id   int auto_increment
        primary key,
    name varchar(100) null
);

create table food_tags
(
    food_id int null,
    tag_id  int null,
    constraint food_tags_ibfk_1
        foreign key (food_id) references food (id),
    constraint food_tags_ibfk_2
        foreign key (tag_id) references tags (id)
);

create index food_id
    on food_tags (food_id);

create index tag_id
    on food_tags (tag_id);
```
The "food" table contains information about different food items. It includes columns such as "id" (auto-incrementing primary key), "name" (name of the food), "brand" (brand of the food, if applicable), "food_group" (the food group it belongs to, chosen from a set of options like Grains, Fruits, Vegetables, Proteins, Dairy, and Oils), "serving_size" (the serving size of the food item), "serving_measurement" (the unit of measurement for the serving size, such as Grams, Cups, Ounces, or Pieces), "created_at" (timestamp indicating when the entry was created), and "calories" (the number of calories in the food).

The "additional_info" table contains additional nutritional information for each food item. It has columns like "food_id" (a foreign key referencing the "id" column of the "food" table), "cholesterol" (amount of cholesterol in the food), "dietary_fibres" (amount of dietary fibers), "total_sugars" (total amount of sugars), "proteins" (amount of proteins), and "sodium" (amount of sodium).

"Fats," focuses specifically on the fat content of the food items. It also has a foreign key "food_id" referencing the "id" column of the "food" table. The table includes columns like "total" (total amount of fats), "saturated_fats" (amount of saturated fats), and "trans_fats" (amount of trans fats).

"Ingredients" as the name implies, stores information about individual ingredients. It has columns such as "id" (auto-incrementing primary key) and "name" (name of the ingredient).

"food_ingredients," serves as a linking table between food items and their respective ingredients. It contains two foreign key columns: "food_id" referencing the "id" column of the "food" table and "ingredient_id" referencing the "id" column of the "ingredients" table. This table establishes a many-to-many relationship, allowing multiple ingredients to be associated with multiple food items.

The table "nutrients" contains information about different nutrients. It includes columns such as "id" (auto-incrementing primary key), "name" (name of the nutrient chosen from a predefined set of options), "amount" (the amount of the nutrient), and "measurement" (the unit of measurement for the nutrient amount, either 'mcg' or 'mg').

The table "food_nutrients" establishes a many-to-many relationship between food items and nutrients. It has two foreign key columns: "food_id" referencing the "id" column of the "food" table, and "nutrient_id" referencing the "id" column of the "nutrients" table. This table allows multiple nutrients to be associated with multiple food items.

Indexes are created on the "food_id" and "nutrient_id" columns in the "food_nutrients" table to enhance query performance.

The table "tags" stores information about tags that can be associated with food items. It includes columns such as "id" (auto-incrementing primary key) and "name" (name of the tag).

The table "food_tags" establishes a many-to-many relationship between food items and tags. It has two foreign key columns: "food_id" referencing the "id" column of the "food" table, and "tag_id" referencing the "id" column of the "tags" table. This table allows multiple tags to be associated with multiple food items.


## Analysis Tables
```
create table ac_focus
(
    ac_focus_id int         not null
        primary key,
    focus_name  varchar(50) not null
);

create table ac_gender
(
    ac_gender_id int         not null
        primary key,
    gender_name  varchar(50) not null
);

create table ac_measurements
(
    ac_measurement_id int         not null
        primary key,
    measurement_name  varchar(10) not null
);

create table ac_nutrients
(
    ac_nutrient_id int         not null
        primary key,
    nutrient_name  varchar(50) not null
);

create table ac_preset_values
(
    ac_gender_id      int           not null,
    ac_focus_id       int           not null,
    ac_nutrient_id    int           not null,
    ac_amount         decimal(8, 2) not null,
    ac_measurement_id int           not null,
    primary key (ac_gender_id, ac_focus_id, ac_nutrient_id),
    constraint ac_preset_values_ibfk_1
        foreign key (ac_gender_id) references ac_gender (ac_gender_id),
    constraint ac_preset_values_ibfk_2
        foreign key (ac_focus_id) references ac_focus (ac_focus_id),
    constraint ac_preset_values_ibfk_3
        foreign key (ac_nutrient_id) references ac_nutrients (ac_nutrient_id),
    constraint ac_preset_values_ibfk_4
        foreign key (ac_measurement_id) references ac_measurements (ac_measurement_id)
);

create index ac_focus_id
    on ac_preset_values (ac_focus_id);

create index ac_measurement_id
    on ac_preset_values (ac_measurement_id);

create index ac_nutrient_id
    on ac_preset_values (ac_nutrient_id);

create table ac_user_tracking
(
    user_id     int not null,
    nutrient_id int not null,
    primary key (user_id, nutrient_id),
    constraint ac_user_tracking_ibfk_1
        foreign key (user_id) references users (id),
    constraint ac_user_tracking_ibfk_2
        foreign key (nutrient_id) references ac_nutrients (ac_nutrient_id)
);

create index nutrient_id
    on ac_user_tracking (nutrient_id);

create table ac_user_values
(
    user_id           int           not null,
    ac_gender_id      int           not null,
    ac_focus_id       int           not null,
    ac_nutrient_id    int           not null,
    ac_amount         decimal(8, 2) not null,
    ac_measurement_id int           not null,
    primary key (user_id, ac_gender_id, ac_focus_id, ac_nutrient_id),
    constraint ac_user_values_ibfk_1
        foreign key (user_id) references users (id),
    constraint ac_user_values_ibfk_2
        foreign key (ac_gender_id) references ac_gender (ac_gender_id),
    constraint ac_user_values_ibfk_3
        foreign key (ac_focus_id) references ac_focus (ac_focus_id),
    constraint ac_user_values_ibfk_4
        foreign key (ac_nutrient_id) references ac_nutrients (ac_nutrient_id),
    constraint ac_user_values_ibfk_5
        foreign key (ac_measurement_id) references ac_measurements (ac_measurement_id)
);

create index ac_focus_id
    on ac_user_values (ac_focus_id);

create index ac_gender_id
    on ac_user_values (ac_gender_id);

create index ac_measurement_id
    on ac_user_values (ac_measurement_id);

create index ac_nutrient_id
    on ac_user_values (ac_nutrient_id);
```
The table "ac_focus" stores different focus options for nutrient tracking. It has columns such as "ac_focus_id" (unique identifier) and "focus_name" (name of the focus).

The table "ac_gender" stores different gender options. It includes columns like "ac_gender_id" (unique identifier) and "gender_name" (name of the gender).

The table "ac_measurements" stores different measurement units. It has columns such as "ac_measurement_id" (unique identifier) and "measurement_name" (name of the measurement unit).

The table "ac_nutrients" stores different nutrient options. It includes columns like "ac_nutrient_id" (unique identifier) and "nutrient_name" (name of the nutrient).

The table "ac_preset_values" defines preset values for nutrients based on gender, focus, and specific nutrient requirements. It includes columns such as "ac_gender_id" and "ac_focus_id" (foreign keys referencing the respective tables), "ac_nutrient_id" (foreign key referencing the "ac_nutrients" table), "ac_amount" (the value of the nutrient amount), and "ac_measurement_id" (foreign key referencing the "ac_measurements" table). The primary key consists of the combination of "ac_gender_id", "ac_focus_id", and "ac_nutrient_id".

Indexes are created on the "ac_focus_id", "ac_measurement_id", and "ac_nutrient_id" columns in the "ac_preset_values" table for improved query performance.

The table "ac_user_tracking" represents the nutrient tracking data for each user. It includes columns such as "user_id" (foreign key referencing the "users" table) and "nutrient_id" (foreign key referencing the "ac_nutrients" table). The primary key consists of the combination of "user_id" and "nutrient_id".

An index is created on the "nutrient_id" column in the "ac_user_tracking" table for improved query performance.

The table "ac_user_values" stores customized nutrient values set by users. It includes columns such as "user_id" (foreign key referencing the "users" table), "ac_gender_id" and "ac_focus_id" (foreign keys referencing the respective tables), "ac_nutrient_id" (foreign key referencing the "ac_nutrients" table), "ac_amount" (the customized value of the nutrient amount), and "ac_measurement_id" (foreign key referencing the "ac_measurements" table). The primary key consists of the combination of "user_id", "ac_gender_id", "ac_focus_id", and "ac_nutrient_id".

Indexes are created on the "ac_focus_id", "ac_gender_id", "ac_measurement_id", and "ac_nutrient_id" columns in the "ac_user_values" table for improved query performance.


## Meal Tables
```
create table meals
(
    id        int auto_increment
        primary key,
    user_id   int                                                      not null,
    meal_date date                                                     not null,
    meal_type enum ('Breakfast', 'Lunch', 'Brunch', 'Dinner', 'Snack') not null,
    notes     varchar(255)                                             null,
    constraint meals_ibfk_1
        foreign key (user_id) references users (id)
);

create table meal_foods
(
    meal_id  int           not null,
    food_id  int           not null,
    servings int default 1 not null,
    constraint meal_foods_ibfk_1
        foreign key (meal_id) references meals (id),
    constraint meal_foods_ibfk_2
        foreign key (food_id) references food (id)
);

create index food_id
    on meal_foods (food_id);

create index meal_id
    on meal_foods (meal_id);

create index user_id
    on meals (user_id);

create table meal_totals
(
    id                   int auto_increment
        primary key,
    meal_id              int                         null,
    total_calories       decimal(10, 2) default 0.00 null,
    ingredient_list      text                        null,
    total_cholesterol    decimal(10, 2) default 0.00 null,
    total_dietary_fibres decimal(10, 2) default 0.00 null,
    total_sugars         decimal(10, 2) default 0.00 null,
    total_proteins       decimal(10, 2) default 0.00 null,
    total_sodium         decimal(10, 2) default 0.00 null,
    total_fat            decimal(10, 2) default 0.00 null,
    total_saturated_fats decimal(10, 2) default 0.00 null,
    total_trans_fats     decimal(10, 2) default 0.00 null,
    total_calcium        decimal(10, 2) default 0.00 null,
    total_chloride       decimal(10, 2) default 0.00 null,
    total_chromium       decimal(10, 2) default 0.00 null,
    total_copper         decimal(10, 2) default 0.00 null,
    total_fluoride       decimal(10, 2) default 0.00 null,
    total_iodine         decimal(10, 2) default 0.00 null,
    total_iron           decimal(10, 2) default 0.00 null,
    total_magnesium      decimal(10, 2) default 0.00 null,
    total_manganese      decimal(10, 2) default 0.00 null,
    total_molybdenum     decimal(10, 2) default 0.00 null,
    total_phosphorous    decimal(10, 2) default 0.00 null,
    total_potassium      decimal(10, 2) default 0.00 null,
    total_selenium       decimal(10, 2) default 0.00 null,
    total_sulfur         decimal(10, 2) default 0.00 null,
    total_vitamin_A      decimal(10, 2) default 0.00 null,
    total_vitamin_B1     decimal(10, 2) default 0.00 null,
    total_vitamin_B2     decimal(10, 2) default 0.00 null,
    total_vitamin_B3     decimal(10, 2) default 0.00 null,
    total_vitamin_B5     decimal(10, 2) default 0.00 null,
    total_vitamin_B6     decimal(10, 2) default 0.00 null,
    total_vitamin_B7     decimal(10, 2) default 0.00 null,
    total_vitamin_B9     decimal(10, 2) default 0.00 null,
    total_vitamin_B12    decimal(10, 2) default 0.00 null,
    total_vitamin_C      decimal(10, 2) default 0.00 null,
    total_vitamin_D      decimal(10, 2) default 0.00 null,
    total_vitamin_E      decimal(10, 2) default 0.00 null,
    total_vitamin_K      decimal(10, 2) default 0.00 null,
    total_zinc           decimal(10, 2) default 0.00 null,
    constraint meal_id
        unique (meal_id)
);
```
The table "meals" represents individual meals logged by users. It includes columns such as "id" (auto-incrementing primary key), "user_id" (foreign key referencing the "users" table), "meal_date" (the date of the meal), "meal_type" (the type of the meal chosen from options like Breakfast, Lunch, Brunch, Dinner, or Snack), and "notes" (additional notes or comments about the meal).

The table "meal_foods" establishes a many-to-many relationship between meals and food items. It includes columns such as "meal_id" (foreign key referencing the "meals" table), "food_id" (foreign key referencing the "food" table), and "servings" (the number of servings of the food item consumed in the meal). It also includes a default value of 1 for servings.

Indexes are created on the "food_id", "meal_id", and "user_id" columns for improved query performance.

The table "meal_totals" stores the total nutritional information for each meal. It includes columns such as "id" (auto-incrementing primary key), "meal_id" (unique identifier referencing the "meals" table), and columns for various nutrient totals. Each nutrient has a corresponding column to store its total value for the meal.

The "meal_id" column has a unique constraint to ensure that each meal has a single entry in the "meal_totals" table.

Overall, these tables allow users to log individual meals, associate food items with meals, and track the total nutritional values for each meal.




