# Project Structure

> EN [English](Project-Structure) | TW [繁體中文](專案架構)

DSOJ is built on the **Next.js App Router** architecture. All front-end and back-end code is located under the `src` directory. Below is an overview of each subdirectory and its purpose:

```
src
├─app
│ ├─about
│ ├─api
│ │ ├─auth
│ │ │ ├─login
│ │ │ ├─logout
│ │ │ └─session
│ │ ├─info
│ │ ├─judge0
│ │ │ └─callback
│ │ ├─problem
│ │ │ ├─tag
│ │ │ │ └─[...tagname]
│ │ │ └─[...id]
│ │ ├─signup
│ │ ├─submission
│ │ └─submit
│ ├─login
│ ├─problem
│ │ └─[...id]
│ ├─signup
│ ├─submit
│ │ └─[...id]
│ └─tags
│ └─[...tag]
├─asset
├─component
├─constant
├─context
├─interface
├─lib
│ └─bootstrap
└─style
└─bootstrap
```

## `app/`

The `app/` directory is the root of the Next.js App Router, responsible for defining both front-end page routes and back-end API routes.

---

## Page Routes (UI Pages)

Each subfolder containing a `page.tsx` file corresponds to a browser-accessible route. These files define the UI content, metadata, and layout structure.

### Common File Structure

- `page.tsx`: The entry point of the route
- `Home.tsx` or other client components: Child components for organising complex UI sections
- `layout.tsx` *(optional)*: Defines shared layout structure, such as navbar or footer
- `loading.tsx` *(optional)*: Displayed whilst the page is loading asynchronously
- `error.tsx` *(optional)*: Displayed if the page encounters an error

---

### Defining Metadata

```tsx
// Static metadata
export const metadata: Metadata = {
    title: 'Problem List',
    description: 'List of problems available on DSOJ.',
};

// Dynamic metadata
export async function generateMetadata({ params }: { params: Promise<{ id: string[]; }>; }) {
    const id = (await params).id[0];
    const res = await fetch(`${envVars.host_url}/api/problem/${id}?simple=1`)
        .then((res) => res.json());

    const problemDetail: IProblem = res.data.problemDetail;
    return {
        title: `Submit - ${id}. ${problemDetail.title}`,
        description: problemDetail.details,
    };
}
```
### [...id] Dynamic Routes
Next.js supports catch-all dynamic routes using the [...] syntax to capture flexible path segments. You can access the values via the params object in the component or API handler.

## API Routes (Server-side Handlers)
Any folder under app/api/ is treated as a server-side API endpoint by Next.js. These routes are typically used to handle requests, perform database operations, or manage authentication logic.

Each API route usually includes a route.ts file that defines request handlers for HTTP methods.
```tsx
export async function GET(req: NextRequest) {
    // Handle GET request
}
```

