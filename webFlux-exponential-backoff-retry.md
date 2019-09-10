Mono<ProductApiResponse> response = webClientBuilder.clone()
        .baseUrl(productApiBaseURL)
        .defaultHeader(HttpHeaders.AUTHORIZATION, "Bearer " + accessToken)
        .build()
        .method(HttpMethod.GET).uri(queryString)
        .retrieve()
        .bodyToMono(ProductApiResponse.class);

    return Mono.defer(() -> response)
        .retry(productApiRetryCount)
        .onErrorMap(exception -> {
            logger.error("Exception while calling Product API ", exception);
            return new Exception("Unable to get product API response", exception);
        }).map(productApiResponse -> {
            logger.debug("Product API Response {}", productApiResponse);
            return productApiResponse;
        });