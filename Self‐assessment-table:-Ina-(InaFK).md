**Self-assessment table example**

| Area               | Item                                                                                                                                                                                                    | Points | Evidence                                                                                                      |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -----: | ------------------------------------------------------------------------------------------------------------- |
| Signals (Baseline) | Major feature store with signals (cart); 3 computeds (total, itemsCount, hasDiscount); 2 effects (persist to storage, analytics); 3 `toSignal` for HTTP; 3 signal inputs; 1 signal query; 1 `untracked` |     90 | Code: links to store, components, effects; Demo: `01:20–03:10` (add to cart), `05:05–05:30` (persist/restore) |
| Signals (Quality)  | Met 6/6 quality checks (no loops, useful computeds, clear boundaries, perf track, tests, README rationale)                                                                                              |     60 | README section “Why Signals”, perf note + screenshot; Tests: links; Demo: `06:10–06:40` (perf)                |
| Router             | Lazy `loadComponent` + resolver for product page; 404 route                                                                                                                                             |     35 | Routes file link; Demo: `03:15–03:50`                                                                         |
| Testing            | E2E for create/edit order flow (happy + error)                                                                                                                                                          |     40 | E2E spec link; CI run link                                                                                    |
| UI                 | Theme switch with CSS tokens (saved to storage)                                                                                                                                                         |



-----------------------------------


Area | Item | Points | Evidence
-- | -- | -- | --
Signals 				& Reactivity | AuthLayoutComponent 				(sidebar 				close/open; breakpointObserver) 				toSignal(), 				signal(), viewChild 				  				 				HomePage 				(get projects) 				toSignal() 				  				 				SidebarComponent 				toSignal(), 				signal() 				  				 				HeaderComponent 				(theme 				toggle (dark/light)) 				signal() | 35 | https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/pull/134 				  				 				https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/pull/128
Performance 				awareness | SidebarComponent use track with @for | 10 | https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/pull/134
Routing 				& Navigation | Functional 				routes with lazy loadComponent 				 Error 				route and 404 				page, 				safe redirects | 35 | https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/pull/128
Testing | Unit 				tests for 				key service with edge cases | 10 | https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/pull/158
UI, 				Styling & Theming | Theme 				switch (dark/light) 				 				 				Responsive 				layout (BreakpointObserver) | 40 | https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/pull/128
Accessibility 				(a11y) | Keyboard 				navigation and focus management across main screens 				 Proper 				semantics and ARIA for forms, dialogs, menus | 40 | https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/pull/59
Internationalization | Two 				languages using Angular i18n or ngx-translate | 20 | https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/pull/59
Team 				process | Board 				+ worklog + dailies - 				keep a shared board (GitHub), short daily updates 				 				Code 				reviews | 30 | https://github.com/users/IevgeniiaAbdulina/projects/6/views/1
Hosting | Firebase | 20 | https://github.com/IevgeniiaAbdulina/FoxFlow-Task-Management-Angular-app/pull/125


