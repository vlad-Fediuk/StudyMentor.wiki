<html>
<body>
<!--StartFragment--><html><head></head>
<p>Each feature gets its own endpoint file. No logic in endpoints — transport layer only.</p>
<h2>File Structure</h2>
<pre><code>Features/
└── Topics/
    ├── TopicEndpoints.cs
    ├── TopicService.cs
    ├── TopicRequest.cs
    └── TopicResponse.cs
</code></pre>
<h2>Endpoint File Template</h2>
<pre><code class="language-csharp">public static class TopicEndpoints
{
    public static IEndpointRouteBuilder MapTopicEndpoints(this IEndpointRouteBuilder routes)
    {
        var group = routes
            .MapGroup("/topics")
            .WithTags("Topics")

        group.MapGet("/", GetAll);
        group.MapGet("/{id:long}", GetById);
        group.MapPost("/", Create);
        group.MapPut("/{id:long}", Update);
        group.MapDelete("/{id:long}", Delete);

        return routes;
    }

    private static async Task&lt;IResult&gt; GetAll(
        ITopicService service,
        CancellationToken ct)
    {
        var items = await service.GetAllAsync(ct);
        return Results.Ok(items.Select(t =&gt; t.ToResponse()));
    }

    private static async Task&lt;IResult&gt; GetById(
        long id,
        ITopicService service,
        CancellationToken ct)
    {
        var item = await service.GetByIdAsync(id, ct);
        return Results.Ok(item.ToResponse());
    }

    private static async Task&lt;IResult&gt; Create(
        TopicRequest request,
        ITopicService service,
        CancellationToken ct)
    {
        var created = await service.CreateAsync(request.FromRequest(), ct);
        return Results.Created($"/topics/{created.Id}", created.ToResponse());
    }

    private static async Task&lt;IResult&gt; Update(
        long id,
        TopicRequest request,
        ITopicService service,
        CancellationToken ct)
    {
        var updated = await service.UpdateAsync(id, request.FromRequest(), ct);
        return Results.Ok(updated.ToResponse());
    }

    private static async Task&lt;IResult&gt; Delete(
        long id,
        ITopicService service,
        CancellationToken ct)
    {
        await service.DeleteAsync(id, ct);
        return Results.NoContent();
    }
}
</code></pre>
<h2>Registration</h2>
<pre><code class="language-csharp">
Extension isn't written
</code></pre>
<h2>Parameter Order Convention</h2>
<pre><code class="language-csharp">private static async Task&lt;IResult&gt; HandlerName(
    string id,               // 1. route params
    TopicRequest request,  // 2. body / query params
    ITopicService service, // 3. DI services — no [FromServices] needed
    CancellationToken ct)  // 4. cancellation token last
</code></pre>
<h2>Status Codes</h2>

Operation | Method | Status | Results method
-- | -- | -- | --
Get list | GET | 200 | Results.Ok(list)
Get by id | GET | 200 | Results.Ok(item)
Create | POST | 201 | Results.Created(url, item)
Update | PUT | 200 | Results.Ok(item)
Delete | DELETE | 204 | Results.NoContent()

</body></html><!--EndFragment-->
</body>
</html>