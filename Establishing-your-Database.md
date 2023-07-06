## Users Table
The table named "users" has the following columns:

    * "id": An auto-incrementing integer column that serves as the primary key.
    * "username": A string column with a maximum length of 50 characters, which cannot be null.
    * "email": A string column with a maximum length of 255 characters, which cannot be null.
    * "password": A string column with a maximum length of 255 characters, which cannot be null.
    * "created_at": A timestamp column that defaults to the current timestamp when a new row is inserted. It can be null.
    * "role": A string column with a maximum length of 255 characters, which defaults to 'user' and cannot be null.
    * "health_focus": An enumeration column that can have values of 'healthy', 'weight_loss', or 'athlete'. It defaults to 'healthy' and cannot be null.
    * "dietary_restrictions": An enumeration column that can have values of 'Unrestricted', 'Vegetarian', 'Vegan', 'Nut Allergy', 'Lactose Intolerance', or 'Other'. It defaults to 'Unrestricted' and cannot be null.
    * "biological_sex": An enumeration column that can have values of 'male' or 'female'. It cannot be null.
    * "profile_privacy": A boolean column stored as a tinyint, which defaults to 1 and can be null.
    * "site_theme": A string column with a maximum length of 255 characters, which defaults to 'blueberry' and can be null.

The table has unique constraints on both the "email" and "username" columns to ensure that no two rows can have the same values in these columns.
`
create table users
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
);
`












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

