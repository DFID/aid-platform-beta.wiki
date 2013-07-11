## High Level Description

The Dev Tracker platform aims to provide transparent access to 

- UK Aid Spend from Reporting Organisations down to the recipient regions & countries in a visual manner
- access to all IATI data via the API

# Architecture Overview

The currently deployed solution looks roughly like this,

![As Is](http://farm8.staticflickr.com/7395/9262281696_c36fc5cd5a_c.jpg)

There are some problems with the current solution due to a high level of technical debt.  Some technologies have become less useful as the architecture evolved and are causing performance bottle necks and needless complexity.

![To Be](http://farm4.staticflickr.com/3799/9262283434_bd6281c8f8_c.jpg)

There is an ongoing process of architectural refactoring to reduce this debt and complexity by automating as uch of the process as possible and reducing the amount of data transformation required.  The new vision looks like this,
