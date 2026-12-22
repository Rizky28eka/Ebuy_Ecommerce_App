<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# eBuy: fashion e-commerce app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

eBuy is a fashion shop interface with onboarding, sign up, a home feed of new trends, product lists, search with filters and price sorting, saved items and an account area.

**Product form:** a mobile app for Android and iOS. It is a UI study with sample products, not a store.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

Filtering is where shop apps get crowded: brand, colour, fit, gender, product type and price all compete for space. This project practises a filter screen and a tabbed shop shell in plain Flutter, without extra packages.

## Features

**Shopping**
- Onboarding and sign up.
- Home feed with new trends.
- Product list, search and saved items.

**Filters**
- Filter by brand, colour, body fit, gender, product type and material.
- Price range and sorting from low to high or high to low.

**Account**
- My details, address book, orders, payment methods, gift cards and help.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |

## Testing

No project tests yet.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/ebuy.git
cd ebuy
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
